# 7. The Ledger

The retry problem is solved, but our balance is still a dead end. It tells us where we are, not how we got there.

## The balance column has reached its limit

**First, there is no history.** `UPDATE accounts SET amount = 400` destroys the 500 that was there. When someone asks, “Why is my balance 400?”, we cannot show a statement or point to the transfer that caused it.

**Second, top-ups appear from nowhere.** A top up does `amount = amount + 500` on one row. The total money in the system grows by 500, but no row says where that 500 came from. We cannot even check “money was not created or lost” when the model has no account for the source.

This is not a new problem. Accountants solved it hundreds of years ago with double-entry bookkeeping.

## The ledger idea

Every money movement is written twice: a **debit** on the account the money leaves, and a **credit** on the account it arrives in. Same amount, same transaction.

Money that comes from outside (a card payment, a bank transfer) is debited from a **platform account**. The platform account represents money the company holds for its users, so it may go below zero. A user account may not.

```
 Top up Asha 500                Asha sends Ravi 100

 Platform  DEBIT  500           Asha  DEBIT  100
 Asha      CREDIT 500           Ravi  CREDIT 100
```

Now every account, including the platform, adds up to zero, always:

```
 Platform -500   Asha 400   Ravi 100      -500 + 400 + 100 = 0
```

If that sum is ever not zero, we have found a bug. More importantly, the entries give us somewhere to start looking.

## The tables

```
 account                 ledger_entry                     transaction
 (USER | PLATFORM) ◀──── account_id                       (TRANSFER | TOP_UP)
                         transaction_id ────────────────▶
                         direction  DEBIT | CREDIT
                         amount, seq, balance_after

 one account     has many entries
 one transaction has exactly two entries: one DEBIT, one CREDIT
```

```sql
CREATE TABLE account (
    id   SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    type VARCHAR(20)  NOT NULL CHECK (type IN ('USER', 'PLATFORM'))
);

CREATE TABLE transaction (
    id         UUID PRIMARY KEY,
    type       VARCHAR(20) NOT NULL CHECK (type IN ('TRANSFER', 'TOP_UP')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ledger_entry (
    id             BIGSERIAL PRIMARY KEY,
    transaction_id UUID        NOT NULL REFERENCES transaction (id),
    account_id     INT         NOT NULL REFERENCES account (id),
    direction      VARCHAR(6)  NOT NULL CHECK (direction IN ('DEBIT', 'CREDIT')),
    amount         BIGINT      NOT NULL CHECK (amount > 0),
    seq            BIGINT      NOT NULL,
    balance_after  BIGINT      NOT NULL,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (account_id, seq)
);
```

* `seq` numbers one account's entries 1, 2, 3. It gives a clean order per account, and `UNIQUE (account_id, seq)` is a safety net: if two transfers ever skipped the lock, both would try to write the same `seq` and one would fail.
* `balance_after` is the account's balance after this entry. The balance is the `balance_after` of the entry with the highest `seq`. One index lookup, no `SUM` over the history.
* `account` has no balance column. There is only one place a balance lives.

## Example

Top up Asha 500, top up Ravi 200, then Asha sends Ravi 100.

| id | transaction | account | direction | amount | seq | balance_after |
|----|---|---|---|---|---|---|
| 1 | T1 top up | Platform | DEBIT  | 500 | 1 | -500 |
| 2 | T1 top up | Asha     | CREDIT | 500 | 1 | 500 |
| 3 | T2 top up | Platform | DEBIT  | 200 | 2 | -700 |
| 4 | T2 top up | Ravi     | CREDIT | 200 | 1 | 200 |
| 5 | T3 transfer | Asha   | DEBIT  | 100 | 2 | 400 |
| 6 | T3 transfer | Ravi   | CREDIT | 100 | 2 | 300 |

Asha's balance is 400 (entry 5), Ravi's is 300, and the platform's is -700. The books still balance: -700 + 400 + 300 = 0.

And Asha's support ticket finally has an answer. Her 500 came from entry 2; 100 left in entry 5.

## We never rewrite the past

The ledger is append-only. If we make a mistake, we create a new transaction that moves the money back. We do not edit the old entry and pretend it never happened.

The database can enforce that rule for the application user:

```sql
REVOKE UPDATE, DELETE ON ledger_entry, transaction FROM wallet_app;
```

## Rebuilding the transfer around the ledger

We do not throw away the work from the previous chapters. The transfer is still one database transaction. We still insert the idempotency key first, and we still lock account rows in id order.

Only the final write changes. Instead of overwriting two balances, we insert one `transaction` row and two immutable `ledger_entry` rows.

```
 BEGIN
 1. insert the idempotency key                           (chapter 6)
 2. lock both account rows, lowest id first              (chapter 4)
 3. read the latest entry of both accounts: seq, balance_after
 4. check: exist, enough money (skip the check for the platform account)
 5. insert transaction, DEBIT entry, CREDIT entry
 6. store the answer under the key
 COMMIT
```

The lock is still on the `account` row, even though this version does not update that row. That detail matters. The latest-entry read is safe because nobody else can slip between reading the position and appending the next entry.

It also handles a brand new account. There may be no ledger entry to lock yet, but there is always an account row.

The current `wallet-service` still updates a balance column. The following is the proposed shape of its ledger version; it is intentionally marked as draft because it is not yet in the service:

```kotlin
private const val SELECT_LATEST_ENTRY =
    "SELECT seq, balance_after FROM ledger_entry WHERE account_id = ? ORDER BY seq DESC LIMIT 1"
private const val INSERT_TRANSACTION =
    "INSERT INTO transaction (id, type) VALUES (?, ?)"
private const val INSERT_ENTRY = """
    INSERT INTO ledger_entry (transaction_id, account_id, direction, amount, seq, balance_after)
    VALUES (?, ?, ?, ?, ?, ?)
"""

data class Position(val seq: Long, val balance: Long)

private fun latestPosition(connection: Connection, accountId: Int): Position =
    connection.prepareStatement(SELECT_LATEST_ENTRY).use { statement ->
        statement.setInt(1, accountId)
        statement.executeQuery().use { rs ->
            if (rs.next()) Position(rs.getLong("seq"), rs.getLong("balance_after")) else Position(0, 0)
        }
    }

// inside the transaction, after the idempotency key and lockAccounts(...)
val senderPosition = latestPosition(connection, senderId)
val receiverPosition = latestPosition(connection, receiverId)

if (sender.type == AccountType.USER && senderPosition.balance < amount) {
    return@use storeAndCommit(TransferResult(422, "422: Account $senderId has ${senderPosition.balance}"))
}

val transactionId = UUID.randomUUID()
insertTransaction(connection, transactionId, type)
insertEntry(connection, transactionId, senderId, DEBIT, amount,
    seq = senderPosition.seq + 1, balanceAfter = senderPosition.balance - amount)
insertEntry(connection, transactionId, receiverId, CREDIT, amount,
    seq = receiverPosition.seq + 1, balanceAfter = receiverPosition.balance + amount)
```

A top up is the same code: the sender is the platform account, the type is `TOP_UP`, and there is no balance check.

## Checks that must always hold

| # | Invariant | How to check |
|---|---|---|
| 1 | All balances add up to 0 | sum of the latest `balance_after` per account |
| 2 | Every transaction has one DEBIT and one CREDIT of the same amount | group entries by `transaction_id` |
| 3 | Per account, `seq` is 1, 2, 3 with no gaps, and each `balance_after` is the previous one plus or minus `amount` | window function over entries ordered by `seq` |
| 4 | No user account is below 0 | latest `balance_after` of user accounts |
| 5 | One idempotency key belongs to at most one transaction | join keys and transactions |

These are read-only checks. We can run them after every load test now, and continuously once we build reconciliation in chapter 11.

## The trade-off we just accepted

| | Balance column | Ledger |
|---|---|---|
| Writes per transfer | 2 updates | 3 inserts |
| Read a balance | 1 row by primary key | 1 row by index (`account_id, seq DESC`) |
| History | none | full |
| Find a bug | impossible | which transaction, which entry |
| Storage | fixed | grows forever (chapter 9) |

The ledger gives us history and an audit trail, but it is not free. We now write more rows, and those rows never go away.

There is one more problem hiding in the design. Every top-up debits the **same** platform account. Every top-up in the system is about to queue behind the same row lock.

Next: [[08 - Hot Accounts]]
