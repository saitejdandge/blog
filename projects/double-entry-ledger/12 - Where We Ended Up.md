# 12. Where We Ended Up

We started with one table and one `UPDATE`. Every piece added since was a reaction to something that broke.

## The path

| Chapters | What broke | What we added | What it cost |
|---|---|---|---|
| 2, 3 | a crash between two updates lost money | one database transaction | nothing, really |
| 3, 4 | two transfers read the same balance and overspent | `SELECT ... FOR UPDATE`, in id order | transfers on the same account queue up |
| 5, 6 | a client retried after a timeout and paid twice | an idempotency key, saved with the money | one more insert per transfer, a table to clean |
| 7 | no history, no way to explain a balance | double-entry ledger, platform account | three inserts per transfer, storage forever |
| 8 | every top up waited on the platform row, and took the whole pool with it | split platform account, lock it last, separate pool | the platform balance is a sum |
| 9, 10 | the ledger grows by 3.6 TB a year, and size turns into lock time | monthly partitions, balance cached on the account row | no global unique `seq`, reconciliation must check it |
| 11 | other systems need to know, without slowing the transfer | outbox, Kafka, reconciliation | at-least-once delivery, idempotent consumers |

## What the transfer looks like now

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

Everything that must be atomic is inside. Everything else (notifications, reports, checks) is outside and reads events.

## The invariants, and what protects each

| Invariant | Protected by | Checked by |
|---|---|---|
| Money is never created or lost | one transaction, double entry | daily sum is 0 |
| No user account below 0 | row lock, then balance check | daily check, per-account stream |
| One request moves money once | idempotency key in the same transaction | daily key-to-transaction check |
| Every balance can be explained | append-only ledger, no `UPDATE`/`DELETE` on entries | per-account `seq` and balance stream |
| Our ledger matches the real money | top ups keyed by provider payment id | settlement file reconciliation |

## What is still open

* **Optimistic locking for user accounts.** It is probably faster when collisions are rare. It needs a load test with many independent account pairs.
* **Pending and posted.** Money leaving to a bank is not instant and can fail days later. That needs a two-step state (hold the money as pending, then post or release it).
* **Beyond one database.** One primary with partitions goes a long way. If writes outgrow it, shard by account. A transfer between accounts on two shards is no longer one transaction, which is a different series.
* **Numbers to measure.** Lock wait and request timeouts, the number of platform sub-accounts, the real bytes per entry, and the ledger version of the chapter 4 load test.

The full design is written up as an RFC: [[RFC - Solution]].

Back to the start: [[index|Double Entry Ledger]]
