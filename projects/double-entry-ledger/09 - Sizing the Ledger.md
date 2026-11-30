# 9. Sizing the Ledger

We have just made an important promise: entries are never edited or deleted. That promise is excellent for auditability, but it means the ledger only moves in one direction.

Before we decide how to store it, let us do the slightly unglamorous work of estimating how quickly it grows.

## Assumptions

| Input | Value |
|---|---|
| Users | 10 million |
| Money movements per user per day | 2 (transfers and top ups) |
| Transactions per day | 20 million |
| Average per second | 20,000,000 / 86,400 ≈ 230 |
| Peak per second (5x average) | about 1,200 |

The peak is already above the roughly 900 operations per second that one locked row handled in chapter 4. That is not automatically a problem for user accounts because their traffic is spread across many rows. It is exactly why the platform account needed to be split in chapter 8.

## What does one entry cost?

Postgres stores a row with a header of about 24 bytes plus a 4 byte pointer in the page. Then the columns:

| ledger_entry column | Type | Bytes |
|---|---|---|
| row header + page pointer | | 28 |
| id | BIGINT | 8 |
| transaction_id | UUID | 16 |
| account_id | INT | 4 |
| direction | VARCHAR(6) | 7 |
| amount | BIGINT | 8 |
| seq | BIGINT | 8 |
| balance_after | BIGINT | 8 |
| created_at | TIMESTAMPTZ | 8 |
| alignment padding | | about 5 |
| **Row** | | **about 100** |

Indexes are often as big as the table:

| Index | Key | Bytes per entry |
|---|---|---|
| primary key | id | about 25 (inserted in order, pages fill well) |
| `UNIQUE (account_id, seq)` | 12 bytes | about 35 (inserted all over the index, pages about 70% full) |
| `transaction_id` | 16 bytes, random UUID | about 35 |
| **All indexes** | | **about 95** |

The estimate is **about 200 bytes per ledger entry**, including indexes. A `transaction` row and its index add roughly another 100 bytes.

These are estimates, not a promise from Postgres. After loading test data, we should measure with `SELECT pg_size_pretty(pg_total_relation_size('ledger_entry'))` and replace the estimate.

## The number that should make us pause

| | Per day | Per month | Per year |
|---|---|---|---|
| Ledger entries (2 per transaction) | 40 million rows, 8 GB | 1.2 billion, 240 GB | 14.6 billion, 2.9 TB |
| Transactions | 20 million rows, 2 GB | 60 GB | 730 GB |
| **Ledger total** | **10 GB** | **300 GB** | **3.6 TB** |

And that is before the costs around the table:

* **WAL.** Every insert is also written to the write-ahead log. It is recycled, but replicas and point-in-time backups need it.
* **Copies.** A standby and a read replica mean the 3.6 TB is stored three times. Backups add more.
* **Retention.** Financial records are usually kept for years (often 7 or more; the exact number depends on the regulator). Five years is about 18 TB of ledger.
* **Idempotency keys.** About 300 bytes each (the stored response is most of it), so about 6 GB a day. Kept for 24 hours, that is a small, steady 6 GB. Never cleaned up, it is another 2 TB a year.

## Where the size starts to hurt

### 1. Size turns into waiting

The `(account_id, seq)` index alone grows by about 500 GB a year. A database server has maybe 64 to 256 GB of memory. Once the index does not fit, an insert often has to read an index page from disk first. Random UUIDs in the `transaction_id` index make it worse: every insert lands on a different page.

Those inserts happen **while the account locks are held** (chapter 7). A slower insert means a longer lock, a longer queue, and more connections waiting in the pool (chapter 8).

The size of the ledger has turned into a latency problem for a transfer that only wanted to move 100.

### 2. Even finding the balance gets slower

The balance is "the latest entry of this account" (chapter 7). It is one index lookup, but in an index of billions of rows that does not fit in memory, so it often needs a disk read. It also runs inside the locked part of every transfer.

### 3. Maintenance starts taking hours

* An append-only table still needs `VACUUM`. Postgres must "freeze" old rows to avoid transaction id wraparound, and on a multi-terabyte table that pass reads everything and takes hours.
* Adding an index, restoring a backup or building a new replica takes hours or days.

### 4. Cleanup is expensive

Deleting expired idempotency keys row by row leaves dead rows that vacuum must clean. At 20 million keys a day that is constant background work.

### 5. Old data costs as much as new data

99% of reads are about the last few weeks (balance, recent history). Five-year-old entries are read for audits, but they sit on the same fast, expensive disk and in the same indexes.

### 6. Reads compete with writes

History pages and statements read a lot of rows. They use the same connection pool and the same memory as transfers.

## So we have two problems now

1. **Keep the working set small**, so the recent part stays in memory and old data can move away cheaply.
2. **Keep the locked part of a transfer short**, so connections do not pile up while Postgres searches through history.

Next: [[10 - Partitioning the Ledger]]
