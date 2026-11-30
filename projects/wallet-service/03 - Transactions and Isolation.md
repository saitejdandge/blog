# 3. Transactions and Isolation

The first failure was easy to reproduce: stop the service between the two updates and money disappears. The fix is also familiar. Put both updates inside one database transaction.

## What a transaction gives us

A transaction is a group of statements that Postgres saves fully (`COMMIT`) or throws away (`ROLLBACK`). People usually summarize the guarantees with the word ACID:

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

That is a good improvement, but notice what we have actually fixed: a crash in the middle of one transfer. We have not yet asked what happens when two transfers run at the same time.

That is where the “I” in ACID—**isolation**—enters the story.

## Isolation in Postgres

### MVCC in one paragraph

Postgres uses MVCC, which is a useful way of saying that it keeps several versions of a row. A reader sees a *snapshot* of what had been committed when its statement started. Readers normally do not wait for writers.

Two writers trying to change the **same row** are different. The second writer waits for the first to commit or roll back. That sounds like it should protect our balance. It does not necessarily, because our application reads the balance first and only writes later.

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

Here are the habits that matter when we take this beyond a local demo:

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

## The uncomfortable part: `BEGIN, UPDATE, UPDATE, COMMIT` is still wrong

At this point it is tempting to say, “We have a transaction now, so we are done.” Let us try that with Asha's account.

Asha has 500. Two requests arrive together: one sends 400 to Ravi, and the other sends 400 to Meera. Our code reads the balance, checks it in the application, and then writes a value calculated from what it read.

At READ COMMITTED, that plain `SELECT` does not lock Asha's row.

```sql
BEGIN;
SELECT id, amount FROM accounts WHERE id = :sender;
UPDATE accounts SET amount = :sender_new_amount WHERE id = :sender;
UPDATE accounts SET amount = :receiver_new_amount WHERE id = :receiver;
COMMIT;
```

```mermaid
sequenceDiagram
    participant T1 as Transfer 1<br/>Asha to Ravi, 400
    participant DB as Postgres
    participant T2 as Transfer 2<br/>Asha to Meera, 400
    T1->>DB: BEGIN
    T2->>DB: BEGIN
    T1->>DB: SELECT Asha
    DB-->>T1: 500
    T2->>DB: SELECT Asha
    DB-->>T2: 500
    Note over T1: 500 >= 400, ok
    Note over T2: 500 >= 400, ok
    T1->>DB: UPDATE Asha = 100
    T1->>DB: UPDATE Ravi = 400
    T2->>DB: UPDATE Asha = 100
    Note over T2,DB: waits for Transfer 1's row lock
    T1->>DB: COMMIT
    Note over T2,DB: lock released, writes the same 100
    T2->>DB: UPDATE Meera = 400
    T2->>DB: COMMIT
    Note over DB: Asha 100, Ravi 400, Meera 400. Total 900
```

| | Before | Expected | Got |
|---|---|---|---|
| Asha | 500 | 100, second transfer refused | 100 |
| Ravi | 0 | 400 | 400 |
| Meera | 0 | 0 | 400 |
| Total | 500 | 500 | **900** |

Both transfers passed the balance check using the same old value. Each wrote a number calculated from that old value, so the second write of Asha's row overwrote the first.

This is a **lost update**. Four hundred has been created from nothing. The transaction protected us from a crash, but it did not protect us from our neighbour.

The receiver side breaks the same way. Two people send 100 to Ravi at the same moment. Both read Ravi = 0, both write 100, and one credit disappears.

## Three ways out

| Way | How | Cost |
|---|---|---|
| Do the check inside the write | `UPDATE accounts SET amount = amount - 400 WHERE id = 1 AND amount >= 400`, then check the row count | works well for one row; the `UPDATE` itself takes the row lock, so it is locking without saying so |
| Raise the isolation level | run at REPEATABLE READ or SERIALIZABLE, retry on `40001` | retry code around every transfer; many retries when one account is busy |
| Lock the rows before reading | `SELECT ... FOR UPDATE`, then read, check and write | others wait in a queue |

For this story, we will take the third way. A transfer touches two rows and has several rules to check—both accounts exist, the sender has enough, and later the account type and status are valid.

Locking first makes the promise explicit: “the values we read are still protected while we decide what to write.” It will also continue to make sense once the transfer starts writing ledger rows instead of changing a balance column.

## The next problem we choose

We will lock the rows before reading them. But two transfers touch two accounts, and locks introduce a new question:

What happens when one transfer goes Asha → Ravi while another goes Ravi → Asha?

Next we make the locks safe by taking them in a consistent order.

Next: [[04 - Locking the Rows]]
