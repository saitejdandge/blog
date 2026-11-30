# 8. Hot Accounts

The ledger fixed our explanation problem and quietly created a throughput problem.

We have made the platform account the other side of every top-up. That means the next bottleneck is not a rare collision between Asha and Ravi. It is one row that everybody needs.

## One row in every top up

User accounts are spread out. Asha and Ravi rarely transfer at the same moment as Meera and Karan, so their locks rarely meet.

The platform account is different. It is one side of **every** top-up.

```
 top up Asha   ──┐
 top up Ravi   ──┤
 top up Meera  ──┼──▶  lock platform row  ──▶  one at a time
 top up Karan  ──┤
 top up ...    ──┘
```

An account that a large share of transactions touches is a **hot account**. The platform account is the classic example. A fees account, a popular merchant, or a payout account can become hot in exactly the same way.

## How bad can one row be?

Chapter 4 measured it already. When every transfer wanted the same two rows, throughput stayed at about **900 per second**, whatever the number of users. Each transfer holds the lock for about 1.1 ms, so one row can do at most about 1 / 1.1 ms ≈ 900 locked transactions per second.

With the ledger, a transfer does more work while holding the lock—reading positions and inserting three rows—so the real number will be lower. And that limit belongs to the **whole system**. Adding more service instances does not help; they all queue on the same row in the same database.

## The part that hurts more: waiting holds a connection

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

In the load test, “most sessions waiting for a lock” was **9 with a pool of 10**. The whole pool was stuck behind one row.

That means a transfer between two quiet accounts can wait for a connection even though neither of its own rows is busy. HikariCP's `connectionTimeout` is 30 seconds by default. One hot row has slowed down work that never needed it.

The obvious reaction is to make the pool bigger. That does not fix the queue. It gives us more transactions waiting on the same row, more database memory usage, and eventually `max_connections`.

## How do we get out of the queue?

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

This changes the lock order from “all accounts by id” to “user accounts by id, then platform accounts by id.” It is still one fixed order for everyone, so it does not reintroduce the deadlock from chapter 4.

It shortens the time the hot row is held. It does not remove the single queue.

### 2. Split the platform account

The more direct fix is to replace the single platform account with N sub-accounts: `platform-00` to `platform-15`. Each top-up picks one, either at random or by hashing the user id.

```
 top up Asha  ──▶ platform-03
 top up Ravi  ──▶ platform-11
 top up Meera ──▶ platform-07      16 rows, 16 queues, about 16x the throughput
```

* The platform balance is the sum of the sub-accounts. Invariant 1 does not change: all accounts, sub-accounts included, add up to 0.
* Platform accounts may go below zero, so a sub-account never runs out and never needs rebalancing.
* Start with a few and add more when one queue gets long. Nothing in the business rules depends on which sub-account received a top-up.

```kotlin
private val platformAccountIds: List<Int> = loadPlatformAccountIds()   // platform-00 .. platform-15

fun platformAccountFor(userId: Int): Int =
    platformAccountIds[Math.floorMod(userId, platformAccountIds.size)]
```

Hashing by user id spreads users evenly and keeps one user's top ups on one sub-account, which makes them easy to read in order. Random spreads a single very busy user too.

### 3. Do not let the hot path take every connection

Even after splitting the account, we should not let top-ups consume every connection. Give them a separate, smaller connection pool—a bulkhead—so they cannot use the connections transfers need.

```
 transfer pool   (8 connections)  ──▶ Postgres
 top up pool     (4 connections)  ──▶ Postgres
```

Inside the top up transaction, set `SET LOCAL lock_timeout = '1s'`. A top up that cannot get the lock fails fast with an error, and the caller retries with the **same idempotency key** (chapter 6), so the retry is safe.

### 4. Drop `balance_after` on the platform side

The platform account has no balance check. We only keep `seq` and `balance_after` on it because every account has them. If platform entries had no running balance, a top up would not need to read the platform's latest entry, and would not need the platform lock at all. The platform balance would be a `SUM` (or a periodic snapshot).

This removes the hot row completely, at the price of two kinds of accounts in the model and a slower platform balance. It may be worth that trade at very high volume.

### 5. Batch the platform side

We could credit the user immediately and write platform debits in batches: collect top-ups for one second, then write one platform entry for the total. That is one lock per second instead of one per top-up.

But now there is a period in which the books do not sum to zero. We also need a background job that can never lose a batch. That is real complexity, so we should keep it for very high volume.

## The proposal

| Step | Do it | Why |
|---|---|---|
| Lock hot accounts last, commit right away | now | free, and shortens every top up's lock |
| Split the platform account into sub-accounts | now | the only change that multiplies throughput; small code change |
| Separate pool and `lock_timeout` for top ups | now | a top up storm can no longer stall transfers |
| No running balance on platform entries | when sub-accounts are not enough | removes the lock, but changes the model |
| Batching | only if needed | adds eventual consistency |

The same rule will apply to any hot account we meet later, such as a large merchant: split it where possible, lock it late, and isolate its traffic.

## The next uncomfortable question

We can now take more top-ups without making the whole service wait behind one row. But every transfer writes three rows, and none of those rows is ever deleted.

How big does that ledger become after a year? After five?

Next: [[09 - Sizing the Ledger]]
