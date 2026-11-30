---
title: Wallet Service
description: Building a wallet one problem at a time, from a balance column to a double-entry ledger with Kafka.
---

We want to build a wallet service, but we do not want to begin with a grand architecture diagram and pretend we knew the answer from day one.

So we will start with the simplest version that could possibly work. Then we will put it under pressure. 

Each time, we will add one idea because the previous idea was not enough.

By the end we will have a double-entry ledger, idempotency, row locking, partitioning, Kafka and reconciliation. More importantly, we will know why each one arrived.

### The working prototype is on GitHub: [saitejdandge/wallet-service](https://github.com/saitejdandge/wallet-service).

## Chapters

- [[01 - The Problem]]: requirements, rules, and what "correct" means
- [[02 - A Simple Wallet]]: one table, one balance column
- [[03 - Transactions and Isolation]]: `BEGIN ... COMMIT`, Postgres isolation levels, and why it is not enough
- [[04 - Locking the Rows]]: `SELECT ... FOR UPDATE`, deadlocks, load test numbers
- [[05 - Retries and Double Payments]]: a timeout does not mean "not done"
- [[06 - Idempotency Keys]]: a retry must not move money twice
- [[07 - The Ledger]]: debit and credit entries, the platform account
- [[08 - Hot Accounts]]: when every top up queues on one row
- [[09 - Sizing the Ledger]]: how big it gets, and why size becomes waiting
- [[10 - Partitioning the Ledger]]: monthly partitions, the balance on the account row
- [[11 - Kafka, Outbox and Reconciliation]]: events without dual writes, and checking the books
- [[12 - Where We Ended Up]]: the full picture and what is still open

## Final Design & Solution

* [[RFC-Wallet-Service-Final-Design]]
