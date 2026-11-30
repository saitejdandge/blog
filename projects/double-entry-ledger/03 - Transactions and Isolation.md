# 3. Transactions and Isolation

## What a transaction gives us

A transaction is a group of statements that is saved fully (`COMMIT`) or not at all (`ROLLBACK`). Databases promise four things, known as ACID:

| Letter | Promise | For our transfer |
|---|---|---|
| A, atomicity | all statements are saved, or none | both updates, or neither |
| C, consistency | constraints hold after every commit | a `CHECK` or `UNIQUE` is never broken |
| I, isolation | concurrent transactions do not see each other's half-done work | how much they see is the *isolation level* |
| D, durability | once committed, it survives a crash | the transfer is done when `COMMIT` returns |

## Version 2: wrap it in a transaction

```sql
BEGIN;
SELECT id, amount FROM accounts WHERE id = 1;   -- Asha: 500
SELECT id, amount FROM accounts WHERE id = 2;   -- Ravi: 0
-- the app checks 500 >= 100
UPDATE accounts SET amount = 400 WHERE id = 1;
UPDATE accounts SET amount = 100 WHERE id = 2;
COMMIT;
```

In Kotlin we turn off autocommit, and commit or roll back ourselves:

```kotlin
dataSource.connection.use { connection ->
    connection.autoCommit = false
    try {
        // read both, check, update both
        connection.commit()
    } catch (error: Throwable) {
        connection.rollback()
        throw error
    }
}
```

A crash between the two updates now rolls both back. The money from chapter 2 is safe.

But atomicity is only the A. The I, isolation, decides what happens when two transfers run at the same time. To see why that matters we need a short detour through how Postgres isolates transactions.

## Isolation in Postgres

### MVCC in one paragraph

Postgres keeps several versions of a row. A reader sees a *snapshot*: the rows as they were committed at some moment. So readers never wait for writers and writers never wait for readers. Two writers of the **same row** do wait: the second one blocks until the first commits or rolls back.

### What can go wrong

| Anomaly | What happens |
|---|---|
| Dirty read | you read data another transaction has not committed yet |
| Non-repeatable read | you read a row twice and get different values, because someone committed in between |
| Phantom read | you run a query twice and new rows appear the second time |
| Lost update | two transactions read the same value, both write a new value based on it, one write is lost |
| Write skew | two transactions read overlapping data, each writes a *different* row, and together they break a rule neither broke alone |

### The levels

| Level | Snapshot taken | Dirty read | Non-repeatable read | Phantom | Lost update | Write skew |
|---|---|---|---|---|---|---|
| READ UNCOMMITTED | behaves as READ COMMITTED in Postgres | no | yes | yes | yes | yes |
| **READ COMMITTED** (default) | at the start of **each statement** | no | yes | yes | yes, if the app reads then writes | yes |
| REPEATABLE READ | at the first statement of the transaction | no | no | no | no, one transaction gets error `40001` | yes |
| SERIALIZABLE | same, plus conflict tracking | no | no | no | no, error `40001` | no, error `40001` |

Two details of READ COMMITTED are important for the rest of the series:

* A plain `SELECT` takes **no lock**. Another transaction can change the row right after you read it.
* An `UPDATE ... WHERE` that has to wait for a locked row re-checks its `WHERE` against the newly committed version before it writes. So `SET amount = amount - 100` is applied to the latest value, never a stale one.

### Standard practices

These are the habits most teams running Postgres in production follow:

| Practice | Why |
|---|---|
| Stay on READ COMMITTED and use explicit locks where a read decides a write | higher levels need retry code everywhere, and SERIALIZABLE costs more |
| If you use REPEATABLE READ or SERIALIZABLE, retry on `40001` (serialization failure) and `40P01` (deadlock) | the database aborts the loser on purpose; aborting is part of the contract |
| Keep transactions short. No HTTP calls, no Kafka sends, no user input inside a transaction | locks are held until commit; a slow call holds them for everyone |
| Lock rows in a fixed order (for example by id) | two transactions that lock in opposite order deadlock |
| Set `lock_timeout` and `statement_timeout` (for example `SET LOCAL lock_timeout = '2s'`) | a request should fail fast instead of waiting forever |
| Set `idle_in_transaction_session_timeout` | a client that opened a transaction and disappeared would hold its locks forever |
| Let constraints guard the data (`CHECK (amount >= 0)`, `UNIQUE`) | the last line of defence when app code has a bug |
| Money in `BIGINT` minor units (or `NUMERIC`), never `float` | floats round |

## Why `BEGIN, UPDATE, UPDATE, COMMIT` is still wrong

Our version 2 transfer is: read, check in the app, write a value computed in the app. At READ COMMITTED the read takes no lock. Asha has 500 and sends 400 to Ravi and 400 to Meera at the same moment:

```
 Transfer 1: Asha -> Ravi, 400        Transfer 2: Asha -> Meera, 400

 BEGIN                                BEGIN
 SELECT Asha -> 500
                                      SELECT Asha -> 500
 500 >= 400, ok
                                      500 >= 400, ok
 UPDATE Asha SET amount = 100
 UPDATE Ravi SET amount = 400
                                      UPDATE Asha SET amount = 100   waits for Transfer 1's row lock
 COMMIT
                                      UPDATE Asha SET amount = 100   runs, writes the same 100
                                      UPDATE Meera SET amount = 400
                                      COMMIT
```

| | Before | Expected | Got |
|---|---|---|---|
| Asha | 500 | 100, second transfer refused | 100 |
| Ravi | 0 | 400 | 400 |
| Meera | 0 | 0 | 400 |
| Total | 500 | 500 | **900** |

Both transfers passed the balance check with the same old value. Each wrote a number it calculated from that old value, so the second write of Asha's row overwrote the first. This is a **lost update**: 400 was created from nothing, and the transaction did nothing to stop it. Atomicity protects against crashes. It does not protect against a neighbour.

The receiver side breaks the same way. Two people send 100 to Ravi at the same moment. Both read Ravi = 0, both write 100, and one credit disappears.

## Three ways out

| Way | How | Cost |
|---|---|---|
| Do the check inside the write | `UPDATE accounts SET amount = amount - 400 WHERE id = 1 AND amount >= 400`, then check the row count | works well for one row; the `UPDATE` itself takes the row lock, so it is locking without saying so |
| Raise the isolation level | run at REPEATABLE READ or SERIALIZABLE, retry on `40001` | retry code around every transfer; many retries when one account is busy |
| Lock the rows before reading | `SELECT ... FOR UPDATE`, then read, check and write | others wait in a queue |

We take the third way. A transfer touches two rows and has several rules to check (both exist, enough money, later: account type and status). Locking first makes "what I read is still true when I write" explicit, and it keeps working when the transfer later writes rows that are not the account row (the ledger, chapter 7).

## What is next

Lock the rows, and make sure two transfers can never lock them in an order that deadlocks.

Next: [[04 - Locking the Rows]]
