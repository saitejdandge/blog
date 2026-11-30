# 9. Sizing the Ledger

A balance column has a fixed size: one row per account. A ledger only grows. Before deciding anything, estimate how fast.

## Assumptions

| Input | Value |
|---|---|
| Users | 10 million |
| Money movements per user per day | 2 (transfers and top ups) |
| Transactions per day | 20 million |
| Average per second | 20,000,000 / 86,400 ≈ 230 |
| Peak per second (5x average) | about 1,200 |

Peak is already above the 900 per second that one locked row could do in chapter 4. That is fine for user accounts, which are spread out. It is exactly why the platform account had to be split in chapter 8.

## Size of one row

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

So **about 200 bytes per ledger entry**, indexes included. The `transaction` row with its index is about 100 bytes.

These are estimates. After loading test data, measure with `SELECT pg_size_pretty(pg_total_relation_size('ledger_entry'))` and replace them.

## Growth

| | Per day | Per month | Per year |
|---|---|---|---|
| Ledger entries (2 per transaction) | 40 million rows, 8 GB | 1.2 billion, 240 GB | 14.6 billion, 2.9 TB |
| Transactions | 20 million rows, 2 GB | 60 GB | 730 GB |
| **Ledger total** | **10 GB** | **300 GB** | **3.6 TB** |

And on top of that:

* **WAL.** Every insert is also written to the write-ahead log. It is recycled, but replicas and point-in-time backups need it.
* **Copies.** A standby and a read replica mean the 3.6 TB is stored three times. Backups add more.
* **Retention.** Financial records are usually kept for years (often 7 or more; the exact number depends on the regulator). Five years is about 18 TB of ledger.
* **Idempotency keys.** About 300 bytes each (the stored response is most of it), so about 6 GB a day. Kept for 24 hours, that is a small, steady 6 GB. Never cleaned up, it is another 2 TB a year.

## What breaks as it grows

### 1. Size turns into waiting

The `(account_id, seq)` index alone grows by about 500 GB a year. A database server has maybe 64 to 256 GB of memory. Once the index does not fit, an insert often has to read an index page from disk first. Random UUIDs in the `transaction_id` index make it worse: every insert lands on a different page.

Those inserts happen **while the account locks are held** (chapter 7). A slower insert means a longer lock, a longer queue behind it, and connections waiting longer in the pool (chapter 8). The size of the table becomes a latency problem for every transfer.

### 2. The balance read gets slower

The balance is "the latest entry of this account" (chapter 7). It is one index lookup, but in an index of billions of rows that does not fit in memory, so it often needs a disk read. It also runs inside the locked part of every transfer.

### 3. Maintenance takes hours

* An append-only table still needs `VACUUM`. Postgres must "freeze" old rows to avoid transaction id wraparound, and on a multi-terabyte table that pass reads everything and takes hours.
* Adding an index, restoring a backup or building a new replica takes hours or days.

### 4. Cleanup is expensive

Deleting expired idempotency keys row by row leaves dead rows that vacuum must clean. At 20 million keys a day that is constant background work.

### 5. Old data costs as much as new data

99% of reads are about the last few weeks (balance, recent history). Five-year-old entries are read for audits, but they sit on the same fast, expensive disk and in the same indexes.

### 6. Reads compete with writes

History pages and statements read a lot of rows. They use the same connection pool and the same memory as transfers.

## Two problems to solve

1. **Keep the working set small**, so the hot part of the data stays in memory and old data can be moved away cheaply.
2. **Keep the locked part of a transfer short**, so connections do not pile up.

Next: [[10 - Partitioning the Ledger]]
