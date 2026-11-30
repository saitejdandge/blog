---
title: Wallet Service
description: Building a wallet one problem at a time, from a balance column to a double-entry ledger with Kafka.
---

We want to build a wallet service, but we do not want to begin with a grand architecture diagram and pretend we knew the answer from day one.

So we will start with the simplest version that could possibly work. Then we will put it under pressure. A crash will expose the first gap. Concurrent transfers will expose the next one. A client retry will create a payment we did not mean to make. Each time, we will add one idea because the previous idea was not enough.

By the end we will have a double-entry ledger, idempotency, row locking, partitioning, Kafka and reconciliation. More importantly, we will know why each one arrived.

The examples come from `wallet-service` (Kotlin, Ktor, Postgres, HikariCP). When we move beyond the prototype, we will say so instead of quietly presenting proposed code as production code.

The working prototype is on GitHub: [saitejdandge/wallet-service](https://github.com/saitejdandge/wallet-service).

## The story we are about to follow

```mermaid
flowchart TD
    A[a balance column] -->|a crash between two updates loses money| B["a transaction (BEGIN ... COMMIT)"]
    B -->|two transfers at the same time overspend| C["row locks (SELECT ... FOR UPDATE)"]
    C -->|a client retries after a timeout and pays twice| D[idempotency keys]
    D -->|we cannot explain how a balance got its value| E[a double-entry ledger]
    E -->|every top up waits on one platform row| F[hot account fixes]
    F -->|the ledger grows by terabytes a year| G[partitioning]
    G -->|other systems need to know what happened| H[outbox, Kafka and reconciliation]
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

## Final Design & Solution

* [[RFC-Wallet-Service-Final-Design]]
