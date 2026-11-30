# 11. Kafka, Outbox and Reconciliation

The transfer itself is now deliberately small. That is good, because the list of people interested in a transfer keeps getting longer.

## Not everything belongs in the transfer

After a transfer commits, many things should happen:

| Who | Needs |
|---|---|
| Notifications | push "You received 100 from Asha" |
| Statements and history | a read model, search, monthly PDFs |
| Analytics and finance | a data warehouse |
| Fraud | look at patterns of transfers |
| Reconciliation | check that the ledger is right, and that it matches the bank |

It is tempting to do all of this immediately after inserting the ledger entries. We should resist that temptation.

These jobs are slow, they call other systems, and chapter 3 already gave us the rule: no network calls while holding account locks. If notifications are down, transfers should still work.

Instead, the wallet publishes **events**, and the other systems read them at their own pace. Kafka is a good fit: it keeps events in order per key, retains them for a while, and lets each consumer move at its own speed.

## The dual-write trap

The obvious code has a gap:

```kotlin
connection.commit()                 // 1. money moved
kafkaProducer.send(transferEvent)   // 2. tell the world
```

| Order | What goes wrong |
|---|---|
| Commit, then send, and the service crashes in between | money moved, no event. The user is never notified, the warehouse is missing a transfer |
| Send, then commit, and the commit fails | event sent. Everyone hears about a transfer that never happened |

The database and Kafka cannot be written atomically by that code. This is the **dual-write** problem, and it has the same shape as the two independent updates from chapter 2: there is a gap where one side has succeeded and the other has not.

## The transactional outbox: write the fact first

Write the event **into the database, in the same transaction as the money**. A separate relay moves it to Kafka afterwards.

```sql
CREATE TABLE outbox (
    id           BIGSERIAL   PRIMARY KEY,
    event_id     UUID        NOT NULL,          -- consumers use it to drop duplicates
    topic        VARCHAR(100) NOT NULL,
    event_key    VARCHAR(100) NOT NULL,          -- Kafka key: the account id
    payload      JSONB       NOT NULL,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

```
 BEGIN
   idempotency key, lock accounts, insert entries, update balances     (chapters 6 to 10)
   INSERT INTO outbox ... one event per ledger entry                  same transaction
 COMMIT

 relay ──reads outbox──▶ Kafka topic ledger.entries ──▶ consumers
```

Now either the money moved and the event exists, or neither happened. The relay can crash and restart; the event waits in the table instead of disappearing.

### The relay

Two common ways to move rows from the outbox to Kafka:

| Relay | How | Notes |
|---|---|---|
| Change data capture (Debezium) | reads the Postgres write-ahead log and publishes each new outbox row | no polling, low delay. Outbox rows can be deleted right after insert, since the log already has them |
| Poller | `SELECT ... FROM outbox ORDER BY id LIMIT 500 FOR UPDATE SKIP LOCKED`, publish, then delete | simple. `SKIP LOCKED` lets several pollers share the work |

There is still an important imperfection. The relay may publish an event, crash before marking it done, and publish it again after restarting. Delivery is **at least once**.

The producer uses `acks=all` and `enable.idempotence=true` for its own retries, but consumers must still handle duplicates. We solved this problem for the API in chapter 6; now we solve it again on the reading side.

### The event

One event per ledger entry, keyed by account id:

```json
{
  "eventId": "0193a5f0-7c1e-7b3a-9f2d-1a2b3c4d5e6f",
  "transactionId": "0193a5f0-7c1d-7e11-8a4b-9c8d7e6f5a4b",
  "type": "TRANSFER",
  "accountId": 2,
  "direction": "DEBIT",
  "amount": 100,
  "seq": 42,
  "balanceAfter": 400,
  "createdAt": "2026-11-30T14:21:07Z"
}
```

Kafka keeps the order of events with the same key, so all events of one account arrive in `seq` order on one partition. Consumers that care about one account (notifications, reconciliation) get a clean, ordered stream.

### Consumers must be idempotent too

At least once means a consumer can see the same event twice. Each consumer keeps the `eventId`s it has processed (or makes its write an upsert), in the same transaction as its own work. This is chapter 6 again, on the reading side.

## Reconciliation

Chapter 7 listed the invariants. Chapter 10 traded some database guarantees—global unique `seq` and a simple foreign key—for a ledger we can operate at scale.

Reconciliation is how we make sure those trade-offs have not allowed the books to drift. It **reports** problems. It never edits the ledger; a fix is always a new transaction.

### 1. Per account, as events arrive

A consumer on `ledger.entries` keeps the last `seq` and balance per account:

```
 expected seq      = last seq + 1                     else: a gap or a duplicate
 expected balance  = last balance ± amount            else: balance_after is wrong
```

That catches a problem seconds after it happens, while the trail is still short and the investigation is still cheap.

### 2. Whole ledger, on a schedule

A daily job on the read replica checks what a single stream cannot:

| Check | Catches |
|---|---|
| Per transaction: one DEBIT, one CREDIT, same amount | a half-written transaction |
| Sum of all balances, platform sub-accounts included, is 0 | money created or lost |
| `account.balance` equals `balance_after` of the entry with `seq = account.last_seq` | the cached balance drifted from the ledger (chapter 10) |
| No user account below 0 | a missed balance check |
| Every idempotency key maps to at most one transaction | a double payment |

### 3. Against the outside world

Top ups come from a card or bank payment provider. Our ledger says what we think happened. The provider's daily settlement file says what really happened to the money.

```mermaid
flowchart LR
    S[provider settlement file] --> M{match by provider payment id}
    L[our TOP_UP transactions] --> M
    M --> ok[matched]
    M --> a[only on their side: we missed a top up]
    M --> b[only on our side: we credited money we never got]
    M --> c[amounts differ]
```

The provider's payment id is the idempotency key we already use for top ups (chapter 6), so matching is a join. Anything that does not match goes to a queue for a person to investigate.

## Putting the whole path together

```sql
BEGIN;
INSERT INTO idempotency_keys (idem_key, request_hash, response_status, response_body)
VALUES (:idem_key, :request_hash, 0, '')
ON CONFLICT (idem_key) DO NOTHING;
SELECT id, type, balance, last_seq FROM account WHERE id IN (:sender, :receiver) ORDER BY id FOR UPDATE;
INSERT INTO transaction (id, type) VALUES (:tx_id, 'TRANSFER');
INSERT INTO ledger_entry (transaction_id, account_id, direction, amount, seq, balance_after)
VALUES (:tx_id, :sender,   'DEBIT',  :amount, :sender_seq + 1,   :sender_balance - :amount),
       (:tx_id, :receiver, 'CREDIT', :amount, :receiver_seq + 1, :receiver_balance + :amount);
UPDATE account SET balance = :sender_balance - :amount,   last_seq = :sender_seq + 1   WHERE id = :sender;
UPDATE account SET balance = :receiver_balance + :amount, last_seq = :receiver_seq + 1 WHERE id = :receiver;
INSERT INTO outbox (event_id, topic, event_key, payload)
VALUES (gen_random_uuid(), 'ledger.entries', :sender::text,   :debit_event),
       (gen_random_uuid(), 'ledger.entries', :receiver::text, :credit_event);
UPDATE idempotency_keys SET response_status = 202, response_body = :response WHERE idem_key = :idem_key;
COMMIT;
```

```mermaid
flowchart TD
    Client -->|"POST /accounts/transfer + Idempotency-Key"| WS[wallet-service]
    subgraph tx [One database transaction]
        t1[insert idempotency key] --> t2[lock accounts: users by id, platform last]
        t2 --> t3[insert transaction + 2 entries]
        t3 --> t4[update account balance + last_seq]
        t4 --> t5[insert outbox events]
    end
    WS --> t1
    t5 --> PG[(Postgres primary)]
    PG -->|WAL| R[standby and read replica]
    PG -->|outbox relay| K[Kafka: ledger.entries, key = account id]
    K --> N[notifications]
    K --> H[history and statements read model]
    K --> W[warehouse, fraud]
    K --> RC[reconciliation]
    PS[provider settlement files] --> RC
```

We started with two balance updates and a happy-path demo. We ended with a short, strongly consistent write transaction, an append-only history, asynchronous consumers, and checks that tell us when the story stops adding up.

There is one last chapter: a look back at how each failure led us here, and what we still have not solved.

Next: [[12 - Where We Ended Up]]
