# 12. Where We Ended Up

Let us rewind for a moment.

We started with one table and one `UPDATE`. It was not a foolish design. It was a useful first step that let us discover the real problems one at a time.

Every piece we added after that was a response to something the previous version could not safely handle.

## The path we took

| Chapters | What broke | What we added | What it cost |
|---|---|---|---|
| 2, 3 | a crash between two updates lost money | one database transaction | nothing, really |
| 3, 4 | two transfers read the same balance and overspent | `SELECT ... FOR UPDATE`, in id order | transfers on the same account queue up |
| 5, 6 | a client retried after a timeout and paid twice | an idempotency key, saved with the money | one more insert per transfer, a table to clean |
| 7 | no history, no way to explain a balance | double-entry ledger, platform account | three inserts per transfer, storage forever |
| 8 | every top up waited on the platform row, and took the whole pool with it | split platform account, lock it last, separate pool | the platform balance is a sum |
| 9, 10 | the ledger grows by 3.6 TB a year, and size turns into lock time | monthly partitions, balance cached on the account row | no global unique `seq`, reconciliation must check it |
| 11 | other systems need to know, without slowing the transfer | outbox, Kafka, reconciliation | at-least-once delivery, idempotent consumers |

## What a transfer looks like now

```
 BEGIN
   INSERT idempotency key ... ON CONFLICT DO NOTHING        retry? return the stored answer
   SELECT ... FROM account WHERE id IN (...) FOR UPDATE      users by id, platform last
   check the rules on account.balance
   INSERT transaction, DEBIT entry, CREDIT entry             current month's partition
   UPDATE account SET balance, last_seq                      both accounts
   INSERT outbox events
   UPDATE idempotency key SET response
 COMMIT
```

Everything that must be atomic is inside the transaction. Everything else—notifications, reports and checks—happens outside and reads events.

## What protects the money now

| Invariant | Protected by | Checked by |
|---|---|---|
| Money is never created or lost | one transaction, double entry | daily sum is 0 |
| No user account below 0 | row lock, then balance check | daily check, per-account stream |
| One request moves money once | idempotency key in the same transaction | daily key-to-transaction check |
| Every balance can be explained | append-only ledger, no `UPDATE`/`DELETE` on entries | per-account `seq` and balance stream |
| Our ledger matches the real money | top ups keyed by provider payment id | settlement file reconciliation |

## What we still have to learn

* **Optimistic locking for user accounts.** It may be faster when collisions are rare. We need a load test with many independent account pairs rather than guessing.
* **Pending and posted.** Money leaving to a bank is not instant and can fail days later. That needs a two-step state (hold the money as pending, then post or release it).
* **Beyond one database.** One primary with partitions goes a long way. If writes outgrow it, we can shard by account—but a transfer between two shards is no longer one database transaction. That is a different series.
* **Numbers to measure.** Lock wait and request timeouts, the number of platform sub-accounts, the real bytes per entry, and the ledger version of the chapter 4 load test.

The full design is written up separately as an RFC: [[RFC-Wallet-Service-Final-Design]].

For this series, though, the important part was the route, not just the destination. We did not start by declaring that we needed Kafka. We started with Asha sending 100 to Ravi, then asked what could go wrong.

Back to the start: [[index|Wallet Service]]
