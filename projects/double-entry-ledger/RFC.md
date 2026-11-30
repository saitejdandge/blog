# RFC-001: Multi-Tenant Double-Entry Ledger & Automated Reconciliation Engine

- **Author:** Engineering
- **Status:** Draft / Request for Comments
- **Target Tier:** Tier-0 Financial Core
- **SLOs:** 99.99% availability | p99 write latency less than 50ms | Zero silent balance drift

## 1. Summary & Goals

This RFC defines the architecture for a strongly consistent, append-only **Double-Entry Ledger** paired with an asynchronous **Reconciliation Engine**. The system serves as the single source of truth for money movement, holds, settlements, and fee attribution across internal products and external payment service providers (PSPs).

### Goals

1. **Strict Accounting Invariants:** Every posted transaction must sum to zero across debits and credits per currency ($\sum \text{Debits} = \sum \text{Credits}$).
    
2. **Immutability & Auditability:** Posted entries are never updated or deleted; corrections happen exclusively via reversing or adjusting journal entries.
    
3. **High-Throughput Hot Accounts:** Support burst writes (greater than 2,000 TPS) against shared platform/clearing accounts without row-lock contention stalling checkout flows.
    
4. **Deterministic Idempotency:** Safely absorb network retries and duplicate upstream events without double-posting.
    
5. **Continuous Reconciliation:** Detect, isolate, and alert on discrepancies between internal ledger postings and external bank/PSP settlement files within 15 minutes of file arrival.
    

### Non-Goals

- General ledger tax reporting, ERP UI, or multi-currency FX rate discovery (FX rates are passed explicitly as transaction inputs).
    
- Direct bank rail connectivity (handled by a separate Payment Gateway service that emits events to this ledger).
    

## 2. System Architecture

The architecture separates synchronous, strongly consistent balance mutations from asynchronous event fan-out and external reconciliation.

### High-Level Component Flow

1. **Ledger API (gRPC/REST):** Validates schema, currency precision (minor units as `INT64`), idempotency keys, and zero-sum balance constraints before opening a database transaction.
    
2. **Core Ledger Store (PostgreSQL / CockroachDB):** Stores accounts, journal headers, immutable posting lines, and an outbox table within a single ACID boundary.
    
3. **Hot-Account Sharding Layer:** Splits high-contention internal accounts (e.g., `platform_fee_clearing`, `psp_settlement_pool`) into $N$ physical sub-accounts (`shard_0`..`shard_N-1`) selected via deterministic hash or round-robin, rolled up asynchronously for reporting.
    
4. **CDC / Transactional Outbox Relay:** Tails the outbox table or WAL and publishes committed `JournalPosted` events to Kafka.
    
5. **Reconciliation Worker:** Ingests external PSP settlement reports, normalizes records, matches them against internal clearing entries using a three-way state machine, and routes breaks to a quarantine queue.
    

## 3. Data Model

All monetary values are stored in **smallest currency minor units** (`BIGINT`, e.g., paise/cents) to eliminate floating-point rounding drift.

### Core Tables

SQL

``` sql
-- 1. Chart of Accounts
CREATE TABLE accounts (
    account_id        UUID PRIMARY KEY,
    tenant_id         UUID NOT NULL,
    parent_account_id UUID NULL REFERENCES accounts(account_id), -- For sharded hot accounts
    account_type      VARCHAR(20) NOT NULL CHECK (account_type IN ('ASSET', 'LIABILITY', 'EQUITY', 'REVENUE', 'EXPENSE')),
    normal_balance    VARCHAR(10) NOT NULL CHECK (normal_balance IN ('DEBIT', 'CREDIT')),
    currency          CHAR(3) NOT NULL,
    allow_negative    BOOLEAN NOT NULL DEFAULT FALSE,
    status            VARCHAR(16) NOT NULL DEFAULT 'ACTIVE',
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. Materialized Balance & Optimistic Concurrency Control
CREATE TABLE account_balances (
    account_id        UUID PRIMARY KEY REFERENCES accounts(account_id),
    posted_balance    BIGINT NOT NULL DEFAULT 0, -- Signed relative to normal_balance
    pending_holds     BIGINT NOT NULL DEFAULT 0, -- Reserved outbound funds
    version           BIGINT NOT NULL DEFAULT 1,
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT chk_available_funds CHECK (
        -- Enforced via trigger/join with accounts.allow_negative in application or DB constraint
        posted_balance - pending_holds >= 0
    )
);

-- 3. Immutable Journal Header (Idempotency Boundary)
CREATE TABLE journal_entries (
    journal_id        UUID PRIMARY KEY,
    tenant_id         UUID NOT NULL,
    idempotency_key   VARCHAR(128) NOT NULL,
    reference_type    VARCHAR(32) NOT NULL, -- e.g., 'ORDER_PAYMENT', 'REFUND', 'SETTLEMENT'
    reference_id      VARCHAR(128) NOT NULL,
    state             VARCHAR(16) NOT NULL CHECK (state IN ('PENDING', 'POSTED', 'VOIDED')),
    effective_at      TIMESTAMPTZ NOT NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (tenant_id, idempotency_key)
);

-- 4. Immutable Posting Lines (Append-Only)
CREATE TABLE posting_lines (
    line_id           UUID PRIMARY KEY,
    journal_id        UUID NOT NULL REFERENCES journal_entries(journal_id),
    account_id        UUID NOT NULL REFERENCES accounts(account_id),
    direction         VARCHAR(6) NOT NULL CHECK (direction IN ('DEBIT', 'CREDIT')),
    amount            BIGINT NOT NULL CHECK (amount > 0),
    currency          CHAR(3) NOT NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 5. Transactional Outbox
CREATE TABLE ledger_outbox (
    event_id          UUID PRIMARY KEY,
    aggregate_id      UUID NOT NULL,
    event_type        VARCHAR(64) NOT NULL,
    payload           JSONB NOT NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at      TIMESTAMPTZ NULL
);
```

### Key Modeling Decisions

- **Two-Phase Reservations (Pending Holds):** Checkout flows create a `PENDING` journal entry that increments `pending_holds` on the user/merchant account. Capture converts the entry to `POSTED` (moving funds from `pending_holds` to `posted_balance`); expiration or cancellation transitions it to `VOIDED` and releases the hold.
    
- **Lock Ordering:** When locking multiple `account_balances` rows in a single transaction, rows are always locked in ascending `account_id` order (`SELECT ... FOR UPDATE ORDER BY account_id`) to eliminate database deadlocks.
    

## 4. Reconciliation Engine Design

External PSPs settle asynchronously in batches (T+1 or intraday) and frequently emit partial captures, chargebacks, or fee adjustments out of order.

### Matching Pipeline

1. **Ingestion & Normalization:** Raw CSV/JSON settlement files from S3/SFTP are parsed into a canonical `external_settlement_records` table keyed by `(psp_name, psp_transaction_id, event_type)`.
    
2. **Deterministic + Fuzzy Window Matching:**
    
    - **Pass 1 (Exact Match):** Joins external records to internal `psp_clearing` posting lines on `psp_transaction_id`, `amount`, and `currency`.
        
    - **Pass 2 (Tolerance / Fee Split Match):** Handles cases where the PSP nets fees directly from the payout (`gross_amount - psp_fee = net_settled`), generating an automated fee-attribution journal entry if within configured basis-point bounds.
        
    - **Pass 3 (Temporal Rollover):** Records within $\pm 24\text{h}$ of UTC midnight cutoff are held in `UNMATCHED_GRACE` before flagging a break.
        
3. **Break Classification & Quarantine:**
    
    - `MISSING_INTERNAL`: PSP settled funds with no matching ledger entry (critical — potential silent capture).
        
    - `MISSING_EXTERNAL`: Ledger posted > 48h ago with no PSP settlement (stuck payout or failed webhook).
        
    - `AMOUNT_MISMATCH`: Dollar/paise discrepancy beyond fee tolerance.
        

## 5. Failure Modes & Mitigations

| Failure scenario | Blast radius | Detection | Mitigation and recovery |
| --- | --- | --- | --- |
| Client/gateway retry storm | Duplicate charge or double credit | High `UNIQUE` constraint hits on `(tenant_id, idempotency_key)` | Return the original committed `journal_id` and `200 OK` when the payload hash matches. Return `409 Conflict` if it differs. |
| Hot-account row lock contention | p99 latency spike across unrelated tenants sharing a clearing account | Lock wait time greater than 10 ms on `account_balances` | Route writes across 32–64 `parent_account_id` shards using `hash(journal_id) % N`; aggregate shard balances with a materialized view or scheduled rollup. |
| DB commit succeeds, Kafka publish fails | Downstream notifications and analytics lag behind the ledger | `ledger_outbox` unpublished row age greater than 5 s | Use the transactional outbox for atomicity. A background relay polls unpublished rows with exponential backoff and idempotent Kafka producer keys based on `journal_id`. |
| Out-of-order PSP settlement feed | False-positive reconciliation breaks | Spike in `MISSING_INTERNAL` breaks | Hold unmatched external records in a two-hour grace state before alerting; rerun matching automatically when late webhooks arrive. |
| Buggy downstream consumer replay | Corrupt downstream read models | Consumer offset lag or checksum mismatch | Include a monotonic `account_version` in ledger events; consumers ignore events where `event.version <= last_processed_version`. |
| Database primary failover | Brief write unavailability (5–15 s) | Health check and connection-pool errors | Use synchronous replication (`RPO = 0`) across availability zones; clients retry with jitter and identical idempotency keys. |

## 6. Key Metrics & Observability

### Correctness & Integrity (Page-Worthy)

- `ledger.invariant.unbalanced_transactions_total`: Must strictly equal `0` (verified both inline and via hourly shadow audit query: `SUM(debits) - SUM(credits)` grouped by `currency`).
- `ledger.reconciliation.unresolved_breaks_amount`: Total monetary value in `AMOUNT_MISMATCH` or `MISSING_INTERNAL` state older than SLA threshold.
- `ledger.balance.negative_violation_attempts`: Count of rejected writes attempting to breach `allow_negative = false`.

### Performance & Saturation

- `ledger.write.latency_ms` (p50, p95, p99): Segmented by single-account vs. multi-account transactions.
- `ledger.db.lock_wait_duration_ms`: Tracks contention on `account_balances` to signal when a hot account needs higher shard count.   
- `ledger.outbox.replication_lag_seconds`: Age of oldest unpublished row in `ledger_outbox`.
- `ledger.reconciliation.time_to_match_seconds`: Time from settlement file arrival to 99.9% match completion.

## 7. Implementation Milestones (Self-Directed Build)

1. **Phase 1 — Core ACID Ledger:** Implement schema, ordered row locking, idempotency middleware, and property-based concurrency tests (100 goroutines/threads hammering random transfers with zero invariant drift).
2. **Phase 2 — Hot-Account Sharding & Holds:** Add `PENDING -> POSTED / VOIDED` lifecycle and benchmark single-account vs. 32-shard clearing throughput under `k6` load.
3. **Phase 3 — Outbox & Reconciliation Worker:** Add Kafka outbox publisher, build a synthetic PSP settlement generator that injects missing records, fee splits, and duplicate rows, and verify automated break quarantine.