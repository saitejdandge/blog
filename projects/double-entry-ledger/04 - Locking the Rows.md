# 4. Locking the Rows

## The idea

Take the lock **before** reading. Whoever gets the lock first works. Everyone else waits until it commits, then reads the new value.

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

`FOR UPDATE` locks every row the `SELECT` returns. Another transaction that wants to lock or update those rows waits. Plain reads (a balance check from another screen) do not wait, because of MVCC.

## The same race, now with locks

```
 Transfer 1: Asha -> Ravi, 400        Transfer 2: Asha -> Meera, 400

 BEGIN                                BEGIN
 lock Asha, Ravi
                                      lock Asha, Meera     waits...
 read Asha = 500, ok
 Asha = 100, Ravi = 400
 COMMIT, locks released
                                      gets the locks
                                      read Asha = 100
                                      100 < 400: refused (422)
                                      COMMIT
```

The second transfer reads after the first one committed, so it sees 100 and refuses. Overspend and lost credit are both gone.

## Deadlock: A to B and B to A

Locks bring a new problem. Asha sends to Ravi while Ravi sends to Asha:

```
 Transfer 1: Asha -> Ravi             Transfer 2: Ravi -> Asha

 lock Asha                            lock Ravi
 lock Ravi   waits for Transfer 2     lock Asha   waits for Transfer 1
```

Each holds what the other needs. Postgres notices after `deadlock_timeout` (1 second by default) and aborts one of them with error `40P01`.

The fix is a rule: **always lock in the same order**. We lock by account id, lowest first, whoever is sender or receiver. Both transfers now try to lock Asha (id 1) first. One gets it, the other waits for it. Nobody holds a lock the other one needs.

`ORDER BY id FOR UPDATE` does this in one statement: Postgres sorts the rows, then locks them in that order.

## The code

This is the transfer in `wallet-service` today (`AccountRepository.kt`), without the idempotency part, which comes in chapter 6.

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

A missing account simply does not come back from the locking query, so "not found" and "locked" are checked by the same statement.

The connection pool matters here. Every request borrows its own connection from HikariCP, so many transfers run at the same time and Postgres decides who waits:

```kotlin
val hikari = HikariConfig()
hikari.jdbcUrl = url
hikari.maximumPoolSize = config.propertyOrNull("postgres.poolSize")?.getString()?.toInt() ?: 10
val dataSource = HikariDataSource(hikari)
```

An earlier version shared one connection behind `synchronized`. That runs one transaction at a time, so it can never overspend, but it also hides every concurrency bug and cannot scale. Locks only mean something once there is a pool.

## Does it hold under load?

The worst case for row locks: many users send money from **one** sender to **one** receiver, so every transfer wants the same two rows. Measured with k6 against the service, pool of 10 connections (`performance/scenarios/concurrent-transfers-same-accounts`):

| Users | Requests/s | p50 | p95 | p99 | Failed | Most sessions waiting for a lock | Deadlocks | Money correct |
|---|---|---|---|---|---|---|---|---|
| 10 | 796 | 4 ms | 59 ms | 130 ms | 0 | 16 | 0 | yes |
| 100 | 901 | 106 ms | 236 ms | 379 ms | 0 | 9 | 0 | yes |
| 20,000 | 570 | 7.9 s | 38.2 s | 55.8 s | 20,280 of 52,342 | 9 | 0 | yes |

What this says:

* **Correctness holds.** Money was right and there were no deadlocks in every run, even when overloaded.
* **Throughput is flat at about 900 per second.** Only one transfer holds the two locks at a time, so one transfer takes about 1.1 ms of lock time. More users only make the queue longer.
* **The whole pool waits on one row.** "Most sessions waiting for a lock" is 9 with a pool of 10: one connection works, nine wait. Remember this for chapter 8.
* **Latency is the queue.** p50 goes from 4 ms to 106 ms between 10 and 100 users, with the same throughput.

## Practices that come with locks

| Practice | In this service |
|---|---|
| Lock in a fixed order | `ORDER BY id FOR UPDATE` |
| Lock as late as possible, commit as soon as possible | validation of the input happens before the transaction starts |
| Never wait forever | `SET LOCAL lock_timeout = '2s'` at the start of the transaction, and a pool `connectionTimeout`. Not set in the code yet; the defaults wait a long time |
| Keep a constraint as a safety net | `CHECK (amount >= 0)` on user accounts would catch a bug that skips the lock |

## The other road: optimistic locking

Instead of waiting, read without a lock and let the write fail if someone changed the row (a version column, or a unique constraint), then retry. It is faster when collisions are rare, and wastes work when they are common. One person rarely sends two transfers at the same moment, so it is a real option for user accounts. We stay pessimistic for now because it needs no retry loop and gives a predictable queue instead of errors.

## What is next

Look again at the 20,000 user run. 20,280 requests failed on the client side because they waited longer than the k6 timeout. But after the test, the database had **5,888 more transfers than the client was told about**. The requests were queued, the client gave up, and the transfers still committed later.

A real client that gives up does one more thing: it tries again.

Next: [[05 - Retries and Double Payments]]
