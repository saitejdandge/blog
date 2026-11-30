# 11. Kafka, Outbox and Reconciliation

## Work that does not belong in the transfer

After a transfer commits, many things should happen:

| Who | Needs |
|---|---|
| Notifications | push "You received 100 from Asha" |
| Statements and history | a read model, search, monthly PDFs |
| Analytics and finance | a data warehouse |
| Fraud | look at patterns of transfers |
| Reconciliation | check that the ledger is right, and that it matches the bank |

None of these can run inside the database transaction. They are slow, they call other systems, and chapter 3 said it plainly: no network calls while holding locks. If the notification service is down, transfers must keep working.

So the wallet publishes **events**, and the others read them at their own pace. Kafka is a good fit: it keeps events in order per key, stores them for days, and lets every consumer read at its own speed.

## The dual write problem

The obvious code has a gap:

```kotlin
connection.commit()                 // 1. money moved
kafkaProducer.send(transferEvent)   // 2. tell the world
```

| Order | What goes wrong |
|---|---|
| Commit, then send, and the service crashes in between | money moved, no event. The user is never notified, the warehouse is missing a transfer |
| Send, then commit, and the commit fails | event sent. Everyone hears about a transfer that never happened |

Two systems, the database and Kafka, cannot be written atomically. This is the **dual write** problem, the same shape as the two `UPDATE`s in chapter 2.

## The transactional outbox

Write the event **into the database, in the same transaction as the money**. A separate process moves it to Kafka afterwards.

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

Either the money moved and the events exist, or neither. The relay can crash and restart. The events wait in the table.

### The relay

Two common ways to move rows from the outbox to Kafka:

| Relay | How | Notes |
|---|---|---|
| Change data capture (Debezium) | reads the Postgres write-ahead log and publishes each new outbox row | no polling, low delay. Outbox rows can be deleted right after insert, since the log already has them |
| Poller | `SELECT ... FROM outbox ORDER BY id LIMIT 500 FOR UPDATE SKIP LOCKED`, publish, then delete | simple. `SKIP LOCKED` lets several pollers share the work |

Either way the relay may publish an event, crash before marking it done, and publish it again. Delivery is **at least once**. The producer uses `acks=all` and `enable.idempotence=true` to avoid duplicates from its own retries, but consumers must still handle duplicates.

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

### Consumers must be idempotent

At least once means a consumer can see the same event twice. Each consumer keeps the `eventId`s it has processed (or makes its write an upsert), in the same transaction as its own work. This is chapter 6 again, on the reading side.

## Reconciliation

Chapter 7 listed the invariants. Chapter 10 traded some database guarantees (global unique `seq`, a foreign key) for size. Reconciliation is how we know the invariants still hold. It **reports** problems. It never edits the ledger; a fix is always a new transaction.

### 1. Per account, as events arrive

A consumer on `ledger.entries` keeps the last `seq` and balance per account:

```
 expected seq      = last seq + 1                     else: a gap or a duplicate
 expected balance  = last balance ± amount            else: balance_after is wrong
```

It catches a problem seconds after it happens, which is when it is cheapest to investigate.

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

```
 provider settlement file ──┐
                            ├──▶ match by provider payment id ──▶ matched
 our TOP_UP transactions ───┘                                 ──▶ only on their side: we missed a top up
                                                              ──▶ only on our side: we credited money we never got
                                                              ──▶ amounts differ
```

The provider's payment id is the idempotency key we already use for top ups (chapter 6), so matching is a join. Anything that does not match goes to a queue for a person to investigate.

## The full write path

```
 Client
   │  POST /accounts/transfer   Idempotency-Key
   ▼
 wallet-service
   │  BEGIN
   │    idempotency key
   │    lock accounts (users by id, platform last)
   │    insert transaction + 2 entries   (current month's partition)
   │    update account balance + last_seq
   │    insert outbox events
   │  COMMIT
   ▼
 Postgres primary ──WAL──▶ standby, read replica
   │
   └── outbox ──relay──▶ Kafka: ledger.entries (key = account id)
                              ├──▶ notifications
                              ├──▶ history / statements read model
                              ├──▶ warehouse, fraud
                              └──▶ reconciliation ◀── provider settlement files
```

## What is next

A look back at the whole path, and what is still open.

Next: [[12 - Where We Ended Up]]
