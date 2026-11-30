# 8. Hot Accounts

## One row in every top up

User accounts are spread out. Asha and Ravi rarely transfer at the same moment as Meera and Karan, so their locks rarely meet. The platform account is different: it is one side of **every** top up.

```
 top up Asha   ──┐
 top up Ravi   ──┤
 top up Meera  ──┼──▶  lock platform row  ──▶  one at a time
 top up Karan  ──┤
 top up ...    ──┘
```

An account that a large share of transactions touch is a **hot account**. The platform account is the classic one. Others: a fees account, a merchant that sells concert tickets, a payout account.

## How bad is it?

Chapter 4 measured it already. When every transfer wanted the same two rows, throughput stayed at about **900 per second**, whatever the number of users. Each transfer holds the lock for about 1.1 ms, so one row can do at most about 1 / 1.1 ms ≈ 900 locked transactions per second.

With the ledger, a transfer does more work while holding the lock (read the latest entries, three inserts), so expect fewer. And that limit is for the **whole system**. Adding more service instances does not help: they all queue on the same row in the same database.

## The worse part: waiting holds a connection

A transaction that waits for a lock is not free. It sits on a database connection the whole time.

```
 wallet-service, pool of 10 connections

 conn 1   top up    holds the platform lock, working
 conn 2   top up    waiting for the platform lock
 conn 3   top up    waiting
 ...
 conn 10  top up    waiting
                                         ┌───────────────────────────────┐
 Meera -> Karan transfer  ──────────────▶│ waiting for a free connection │  (has nothing to do
                                         └───────────────────────────────┘   with the platform)
```

In the load test, "most sessions waiting for a lock" was **9 with a pool of 10**: the whole pool was stuck behind one row. A transfer between two quiet accounts would wait for a connection (HikariCP's `connectionTimeout` is 30 seconds by default) even though its own rows are free. One hot row slows down everyone.

Making the pool bigger does not fix it. More connections means more transactions queued on the same row, more memory on the database (each Postgres connection is a process), and eventually `max_connections`.

## The ideas

### 1. Lock the hot row last, hold it shortest

The lock is held from the moment it is taken until commit. So take it as late as possible:

```
 BEGIN
 insert the idempotency key
 lock the user account, read its latest entry, check everything
 lock the platform account            <- as late as possible
 read its latest entry, insert the transaction and both entries
 COMMIT                               <- immediately
```

This changes the lock order from "by id" to "user accounts by id, then platform accounts by id". That is still one fixed order for everyone, so it still cannot deadlock. It shortens the hold time, but there is still one row.

### 2. Split the platform account

Replace the single platform account with N sub-accounts: `platform-00` to `platform-15`. Each top up picks one, at random or by a hash of the user id.

```
 top up Asha  ──▶ platform-03
 top up Ravi  ──▶ platform-11
 top up Meera ──▶ platform-07      16 rows, 16 queues, about 16x the throughput
```

* The platform balance is the sum of the sub-accounts. Invariant 1 does not change: all accounts, sub-accounts included, add up to 0.
* Platform accounts may go below zero, so a sub-account never runs out and never needs rebalancing.
* Start with a few and add more when one queue gets long. Nothing depends on which sub-account a top up used.

```kotlin
private val platformAccountIds: List<Int> = loadPlatformAccountIds()   // platform-00 .. platform-15

fun platformAccountFor(userId: Int): Int =
    platformAccountIds[Math.floorMod(userId, platformAccountIds.size)]
```

Hashing by user id spreads users evenly and keeps one user's top ups on one sub-account, which makes them easy to read in order. Random spreads a single very busy user too.

### 3. Do not let the hot path take every connection

Give top ups a separate, smaller connection pool (a bulkhead), so they can never use the connections transfers need.

```
 transfer pool   (8 connections)  ──▶ Postgres
 top up pool     (4 connections)  ──▶ Postgres
```

Inside the top up transaction, set `SET LOCAL lock_timeout = '1s'`. A top up that cannot get the lock fails fast with an error, and the caller retries with the **same idempotency key** (chapter 6), so the retry is safe.

### 4. Drop `balance_after` on the platform side

The platform account has no balance check. We only keep `seq` and `balance_after` on it because every account has them. If platform entries had no running balance, a top up would not need to read the platform's latest entry, and would not need the platform lock at all. The platform balance would be a `SUM` (or a periodic snapshot).

This removes the hot row completely, at the price of two kinds of accounts in the model and a slower platform balance. Worth it at very high volume.

### 5. Batch the platform side

Credit the user right away, but write the platform debit in batches: collect top ups for one second, write one platform entry for the total. One lock per second instead of one per top up. The cost is a moment where the books do not sum to zero, and a background job that must never lose a batch. That is real complexity, and it needs the pending and posted states that come with external payments. Only for very high volume.

## The proposal

| Step | Do it | Why |
|---|---|---|
| Lock hot accounts last, commit right away | now | free, and shortens every top up's lock |
| Split the platform account into sub-accounts | now | the only change that multiplies throughput; small code change |
| Separate pool and `lock_timeout` for top ups | now | a top up storm can no longer stall transfers |
| No running balance on platform entries | when sub-accounts are not enough | removes the lock, but changes the model |
| Batching | only if needed | adds eventual consistency |

The same applies to any hot account that appears later, like a big merchant: split it, lock it last, isolate its traffic.

## What is next

The service can now take far more top ups and transfers. Each one writes three rows that are never deleted. How big does that get?

Next: [[09 - Sizing the Ledger]]
