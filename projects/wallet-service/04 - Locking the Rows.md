# 4. Locking the Rows

The transaction stopped crashes from leaving half a transfer behind. It did not stop two requests from both believing that Asha had 500.

Now we change the order of the conversation with the database: before we ask for a balance, we reserve the account row.

## The idea

Take the lock **before** reading. Whoever gets it first works. Everyone else waits. When the lock is released, the next transfer reads the value the first transfer actually committed.

```sql
BEGIN;
SELECT id, name, amount FROM accounts
 WHERE id IN (1, 2)
 ORDER BY id
 FOR UPDATE;                                 -- lock both rows
-- the app checks the balance on values nobody else can change now
UPDATE accounts SET amount = ? WHERE id = 1;
UPDATE accounts SET amount = ? WHERE id = 2;
COMMIT;                                      -- locks released
```

`FOR UPDATE` locks every row returned by the `SELECT`. Another transaction that wants to lock or update those rows waits. A plain balance read from another screen still does not wait, because MVCC gives readers their own snapshot.

## The same race, now with locks

```sql
BEGIN;
SELECT id, amount FROM accounts WHERE id IN (:sender, :receiver) ORDER BY id FOR UPDATE;
UPDATE accounts SET amount = :sender_new_amount WHERE id = :sender;
UPDATE accounts SET amount = :receiver_new_amount WHERE id = :receiver;
COMMIT;
```

```mermaid
sequenceDiagram
    participant T1 as Transfer 1<br/>Asha to Ravi, 400
    participant DB as Postgres
    participant T2 as Transfer 2<br/>Asha to Meera, 400
    T1->>DB: BEGIN, lock Asha and Ravi
    DB-->>T1: locks granted
    T2->>DB: BEGIN, lock Asha and Meera
    Note over T2,DB: waits, Asha is locked
    T1->>DB: read Asha = 500, ok
    T1->>DB: Asha = 100, Ravi = 400
    T1->>DB: COMMIT, locks released
    DB-->>T2: locks granted
    T2->>DB: read Asha
    DB-->>T2: 100
    Note over T2: 100 < 400, refused (422)
    T2->>DB: COMMIT
```

This time the second transfer reads after the first one commits. It sees 100 and refuses. The overspend is gone, and so is the lost credit on the receiver side.

## Deadlock: A to B and B to A

The first time we run this version, another problem appears. Asha sends to Ravi while Ravi sends to Asha:

```sql
BEGIN;
SELECT * FROM accounts WHERE id = :sender FOR UPDATE;
SELECT * FROM accounts WHERE id = :receiver FOR UPDATE;
-- ...
COMMIT;
```

```mermaid
sequenceDiagram
    participant T1 as Transfer 1<br/>Asha to Ravi
    participant DB as Postgres
    participant T2 as Transfer 2<br/>Ravi to Asha
    T1->>DB: lock Asha
    DB-->>T1: granted
    T2->>DB: lock Ravi
    DB-->>T2: granted
    T1->>DB: lock Ravi
    Note over T1,DB: waits for Transfer 2
    T2->>DB: lock Asha
    Note over T2,DB: waits for Transfer 1
    Note over T1,T2: deadlock, nobody can move
```

Each transaction is holding the row the other one needs. Neither can make progress. Postgres eventually notices—after `deadlock_timeout`, one second by default—and aborts one with error `40P01`.

The fix is a small rule with a big payoff: **always lock in the same order**. We use account id, lowest first, regardless of who is sending.

Now both transfers try to lock Asha (id 1) first. One gets it and the other waits. Neither can hold the first lock while waiting for a later lock that the other transaction already owns.

`ORDER BY id FOR UPDATE` does this in one statement: Postgres sorts the rows, then locks them in that order.

## The code

This is the shape of the transfer in `wallet-service` today (`AccountRepository.kt`). We have left out idempotency for the moment; that problem deserves its own chapter.

```kotlin
private const val SELECT_ACCOUNTS_FOR_UPDATE =
    "SELECT id, name, amount FROM accounts WHERE id IN (?, ?) ORDER BY id FOR UPDATE"
private const val UPDATE_AMOUNT = "UPDATE accounts SET amount = ? WHERE id = ?"

// Every transfer borrows its own connection, so transfers run at the same time.
// When two of them want the same account row, Postgres makes the second one wait.
dataSource.connection.use { connection ->
    connection.autoCommit = false
    try {
        // Lock both rows, lowest id first, so A->B and B->A cannot deadlock.
        val accounts = lockAccounts(connection, senderId, receiverId)
        val sender = accounts[senderId] ?: return@use notFound(senderId)
        val receiver = accounts[receiverId] ?: return@use notFound(receiverId)

        if (sender.amount < amount) {
            return@use TransferResult(422, "422: Account $senderId has ${sender.amount}, cannot send $amount")
        }

        updateAmount(connection, sender.copy(amount = sender.amount - amount))
        updateAmount(connection, receiver.copy(amount = receiver.amount + amount))
        connection.commit()
        // ...
    } catch (error: Throwable) {
        connection.rollback()
        throw error
    }
}
```

```kotlin
/** Locks the rows of both accounts until commit or rollback. Returns the ones that exist, by id. */
private fun lockAccounts(connection: Connection, firstId: Int, secondId: Int): Map<Int, Account> =
    connection.prepareStatement(SELECT_ACCOUNTS_FOR_UPDATE).use { statement ->
        statement.setInt(1, firstId)
        statement.setInt(2, secondId)
        statement.executeQuery().use { resultSet ->
            buildMap {
                while (resultSet.next()) {
                    val id = resultSet.getInt("id")
                    put(id, Account(id, resultSet.getString("name"), resultSet.getLong("amount")))
                }
            }
        }
    }
```

A missing account simply does not come back from the locking query. The same statement therefore tells us which accounts exist and locks the ones that do.

The connection pool matters here. Every request borrows its own connection from HikariCP, so many transfers run at the same time and Postgres decides who waits:

```kotlin
val hikari = HikariConfig()
hikari.jdbcUrl = url
hikari.maximumPoolSize = config.propertyOrNull("postgres.poolSize")?.getString()?.toInt() ?: 10
val dataSource = HikariDataSource(hikari)
```

An earlier version shared one connection behind `synchronized`. That version cannot overspend because it runs one transaction at a time. It also hides every concurrency bug and cannot scale.

Locks only become a real concurrency design once the service has a pool and several transactions can actually meet each other.

## Does it hold under load?

The worst case for row locks is easy to describe: many users send money from **one** sender to **one** receiver. Every request wants the same two rows.

We measured that case with k6 and a pool of 10 connections (`performance/scenarios/concurrent-transfers-same-accounts`):

| Users | Requests/s | p50 | p95 | p99 | Failed | Most sessions waiting for a lock | Deadlocks | Money correct |
|---|---|---|---|---|---|---|---|---|
| 10 | 796 | 4 ms | 59 ms | 130 ms | 0 | 16 | 0 | yes |
| 100 | 901 | 106 ms | 236 ms | 379 ms | 0 | 9 | 0 | yes |
| 20,000 | 570 | 7.9 s | 38.2 s | 55.8 s | 20,280 of 52,342 | 9 | 0 | yes |

The table tells a useful story:

* **Correctness holds.** Money was right and there were no deadlocks in every run, even when overloaded. That is the part we wanted.
* **Throughput is flat at about 900 per second.** Only one transfer holds the two locks at a time, so more users do not create more capacity. They only make the queue longer.
* **The whole pool waits on one row.** With a pool of 10, as many as 9 sessions wait while one works. Keep that number in mind; it becomes important when we introduce the platform account.
* **Latency is the queue.** p50 goes from 4 ms to 106 ms between 10 and 100 users, with the same throughput.

## Practices that come with locks

| Practice | In this service |
|---|---|
| Lock in a fixed order | `ORDER BY id FOR UPDATE` |
| Lock as late as possible, commit as soon as possible | validation of the input happens before the transaction starts |
| Never wait forever | `SET LOCAL lock_timeout = '2s'` at the start of the transaction, and a pool `connectionTimeout`. Not set in the code yet; the defaults wait a long time |
| Keep a constraint as a safety net | `CHECK (amount >= 0)` on user accounts would catch a bug that skips the lock |

## A road we are not taking yet: optimistic locking

There is another reasonable design: read without a lock, let the write fail if somebody changed the row, and retry. That is optimistic locking. It can be faster when collisions are rare, but it wastes work when collisions are common.

One person rarely sends two transfers at exactly the same moment, so optimistic locking may be a good option for user accounts. We will stay pessimistic for now because it gives us a predictable queue and avoids adding a retry loop before we have dealt with a more important kind of retry.

## What is next

Before moving on, look again at the 20,000-user run. 20,280 requests failed on the client side because they waited longer than the k6 timeout. But after the test, the database had **5,888 more transfers than the client was told about**.

The requests were queued. The client gave up. Some of the transfers still committed later.

A real client that gives up does one more thing: it tries again.

Next: [[05 - Retries and Double Payments]]
