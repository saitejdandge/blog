# 10. Partitioning the Ledger

The estimate from the last chapter is too large for us to treat the ledger as one undifferentiated pile of rows. Most requests care about recent money movement. Auditors care about old movement, but they do not need yesterday's pages sitting in the same working set.

The natural next question is: can we keep the table looking like one table to the application while storing it in smaller pieces?

## The idea: one logical table, many physical pieces

Split one huge table into many smaller tables by time, and let Postgres treat them as one. Postgres calls this **declarative partitioning**. Queries and inserts still use `ledger_entry`. Postgres sends each row to the right partition, and skips partitions a query cannot need (**partition pruning**).

```
 ledger_entry  (one table to the application)
 ├── ledger_entry_2026_09   240 GB   cold, read for audits
 ├── ledger_entry_2026_10   240 GB
 ├── ledger_entry_2026_11   240 GB   hot: every insert goes here, its indexes stay in memory
 └── ledger_entry_2026_12             created in advance, empty
```

## Month or year?

| Partition by | Size of one partition | Count after 5 years | Verdict |
|---|---|---|---|
| Year | 3.6 TB | 5 | the hot partition is the same problem as before |
| **Month** | **300 GB** | **60** | the current month's indexes are small enough to stay mostly in memory |
| Day | 10 GB | 1,800 | too many partitions; planning a query that cannot prune gets slow |

For these numbers, monthly partitions are a reasonable starting point. If volume grows ten times, we revisit the choice—possibly with weekly partitions.

## The table

```sql
CREATE TABLE ledger_entry (
    id             BIGSERIAL,
    transaction_id UUID        NOT NULL,
    account_id     INT         NOT NULL REFERENCES account (id),
    direction      VARCHAR(6)  NOT NULL CHECK (direction IN ('DEBIT', 'CREDIT')),
    amount         BIGINT      NOT NULL CHECK (amount > 0),
    seq            BIGINT      NOT NULL,
    balance_after  BIGINT      NOT NULL,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);

CREATE INDEX ON ledger_entry (account_id, created_at DESC, id DESC);   -- history
CREATE INDEX ON ledger_entry (transaction_id);                          -- one transaction

CREATE TABLE ledger_entry_2026_11 PARTITION OF ledger_entry
    FOR VALUES FROM ('2026-11-01') TO ('2026-12-01');
CREATE TABLE ledger_entry_2026_12 PARTITION OF ledger_entry
    FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
CREATE TABLE ledger_entry_default PARTITION OF ledger_entry DEFAULT;
```

The `transaction` table is partitioned the same way, by `created_at`.

Indexes created on the parent are created on every partition, including future ones.

## The price of making the table manageable

Partitioning is not free. Three guarantees from chapter 7 need a second look.

### 1. No global unique constraint

In Postgres, a unique constraint on a partitioned table must include the partition key. `PRIMARY KEY (id)` has to become `PRIMARY KEY (id, created_at)`. And `UNIQUE (account_id, seq)`, our safety net, could only be enforced inside one month, which makes it useless.

So the guarantee that `seq` never repeats has to come from somewhere else: the account row lock plus `last_seq` stored on the account, which we will add in the next section. Reconciliation (chapter 11) checks for gaps and repeats after the fact.

### 2. No simple foreign key to `transaction`

A foreign key to a partitioned table must point at its full primary key, `(id, created_at)`. We drop the foreign key from `ledger_entry` to `transaction`. Both are written in the same database transaction, and invariant 2 ("every transaction has one debit and one credit") is checked by reconciliation.

### 3. “The latest entry” is no longer cheap

`ORDER BY seq DESC LIMIT 1` without a time filter cannot prune. Postgres has to look into every partition's index. For an account that has been quiet for a year, it walks back through twelve cold partitions. And this read happens inside the locked part of every transfer.

## Put the current position where we already lock

Every transfer already locks the account row. We can use that fact instead of fighting it: keep the account's current position on that row, and update it in the same transaction as the ledger entries.

```sql
ALTER TABLE account
    ADD COLUMN balance  BIGINT NOT NULL DEFAULT 0,
    ADD COLUMN last_seq BIGINT NOT NULL DEFAULT 0;
```

```
 BEGIN
 1. insert the idempotency key
 2. SELECT id, type, balance, last_seq FROM account
     WHERE id IN (?, ?) ORDER BY id FOR UPDATE           lock, and read the position in one step
 3. check the rules on balance
 4. insert transaction + DEBIT entry + CREDIT entry       seq = last_seq + 1, balance_after = new balance
 5. UPDATE account SET balance = ?, last_seq = ? WHERE id = ?   (both accounts)
 6. store the answer under the key
 COMMIT
```

The locked part of a transfer no longer searches the ledger for the current balance. It reads the two rows it already locked, then appends to the current month's partition.

This looks a lot like the `wallet-service` code from chapter 4: `SELECT ... FOR UPDATE`, then `UPDATE accounts SET amount = ?`. The balance column has come back, but it means something different now:

| | Chapter 2 | Now |
|---|---|---|
| Source of truth | the balance column | the ledger |
| Balance column | the only record | a cache of the latest `balance_after`, updated in the same transaction |
| If they disagree | nothing to compare with | the ledger is right, and reconciliation raises an alert |

Two numbers that must always be equal is a risk. It is safe here because both are written in one transaction, under one lock. And it is checked: `account.balance` must equal the `balance_after` of the entry with `seq = account.last_seq`.

## Teach reads to tell Postgres what time they need

Pruning only works when the query says which time it needs. History uses keyset pagination by time, which is also faster than `OFFSET`:

```sql
-- first page
SELECT id, transaction_id, direction, amount, balance_after, created_at
FROM ledger_entry
WHERE account_id = ?
  AND created_at > now() - interval '90 days'
ORDER BY created_at DESC, id DESC
LIMIT 50;

-- next page: continue after the last row of the previous page
  AND (created_at, id) < (?, ?)
```

The app shows recent history by default and asks for an explicit date range for older months.

## Living with partitions

| Task | How |
|---|---|
| Create future partitions | a scheduled job (or the `pg_partman` extension) creates the next three months ahead |
| Default partition | catches rows with no partition. It should stay empty. Alert if it is not |
| Old months | `ALTER TABLE ledger_entry DETACH PARTITION ledger_entry_2021_11 CONCURRENTLY`, export it to cheap storage (for example Parquet files in object storage), keep it as long as the regulator requires, then drop it |
| Vacuum | runs per partition. Old months are frozen once and never touched again |

Detaching a month is instant and leaves no dead rows. Deleting a month row by row would take hours and bloat the table.

### Idempotency keys stay one table

It is tempting to partition `idempotency_keys` by day and drop old days. But the unique key would have to include the day, and a retry just after midnight would land in a new partition and run the payment again. At about 6 GB in the table at any time, it is cheaper to keep one table and delete expired keys in small batches:

```sql
DELETE FROM idempotency_keys
WHERE idem_key IN (
    SELECT idem_key FROM idempotency_keys
    WHERE created_at < now() - interval '24 hours'
    LIMIT 10000
);
```

## What this does for waiting connections

Partitioning makes the hot data small. These keep the locked part short and the pool free:

| Change | Effect |
|---|---|
| Current month's indexes fit in memory | inserts stop waiting for disk reads, so locks are held for less time |
| Balance on the locked account row | no ledger read while holding locks |
| Time-ordered ids (UUIDv7) for transactions | new ids go to the end of the index, not to a random page |
| History and statements on a read replica, with their own pool | long reads no longer take connections or memory from transfers. The replica can lag, so a transfer never reads a balance there |
| A pooler like PgBouncer in transaction mode | many service instances share few real database connections. `SET LOCAL lock_timeout` still works, because it lives inside one transaction |

## Before and after

| | One table | Monthly partitions |
|---|---|---|
| Hot indexes | the whole history, terabytes | one month, a few dozen GB |
| Read in the locked part of a transfer | latest entry from a huge index | two locked account rows |
| Remove old data | delete billions of rows | detach a partition |
| Vacuum and freeze | the whole table, hours | one partition at a time |
| Unique `(account_id, seq)` | enforced by the database | enforced by the lock and `last_seq`, checked by reconciliation |

The transfer is now short and contains only what must be atomic. But we have not finished the story.

Other systems still need to know that a transfer happened. The user wants a notification, finance wants reports, and somebody has to keep checking that the books still balance.

None of that should run while we hold account locks. We need a way to publish what happened without creating another version of the two-write problem.

Next: [[11 - Kafka, Outbox and Reconciliation]]
