# Double Entry Ledger

Building a wallet, one problem at a time. The series starts with the simplest code that could work. Each chapter breaks it, then fixes it. The goal is not to show the final design first, but to show why every piece of it is there.

The code comes from `wallet-service` (Kotlin, Ktor, Postgres, HikariCP). Where a step is not in the code yet, the chapter says so.

## The path

```
 a balance column
   │  a crash between two updates loses money
   ▼
 a transaction (BEGIN ... COMMIT)
   │  two transfers at the same time overspend
   ▼
 row locks (SELECT ... FOR UPDATE)
   │  a client retries after a timeout and pays twice
   ▼
 idempotency keys
   │  we cannot explain how a balance got its value
   ▼
 a double-entry ledger
   │  every top up waits on one platform row
   ▼
 hot account fixes
   │  the ledger grows by terabytes a year
   ▼
 partitioning
   │  other systems need to know what happened
   ▼
 outbox, Kafka and reconciliation
```

## Chapters

1. [[01 - The Problem]]: requirements, rules, and what "correct" means
2. [[02 - A Simple Wallet]]: one table, one balance column
3. [[03 - Transactions and Isolation]]: `BEGIN ... COMMIT`, Postgres isolation levels, and why it is not enough
4. [[04 - Locking the Rows]]: `SELECT ... FOR UPDATE`, deadlocks, load test numbers
5. [[05 - Retries and Double Payments]]: a timeout does not mean "not done"
6. [[06 - Idempotency Keys]]: a retry must not move money twice
7. [[07 - The Ledger]]: debit and credit entries, the platform account
8. [[08 - Hot Accounts]]: when every top up queues on one row
9. [[09 - Sizing the Ledger]]: how big it gets, and why size becomes waiting
10. [[10 - Partitioning the Ledger]]: monthly partitions, the balance on the account row
11. [[11 - Kafka, Outbox and Reconciliation]]: events without dual writes, and checking the books
12. [[12 - Where We Ended Up]]: the full picture and what is still open

## Design

* [[RFC - Solution]]
