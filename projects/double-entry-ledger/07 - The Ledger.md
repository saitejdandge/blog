# 7. The Ledger

## Two problems with a balance column

**No history.** `UPDATE accounts SET amount = 400` destroys the 500 that was there. We cannot answer "why is my balance 400", show a statement, or find the transfer that caused a wrong balance. A regulator or an auditor will ask for all three.

**Money from nowhere.** A top up does `amount = amount + 500` on one row. The total money in the system just grew by 500, and no row says where it came from. "The total never changes" (invariant 1) cannot even be checked, because top ups change it on purpose.

Accountants solved both problems a few hundred years ago.

## Double entry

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

If that sum is ever not zero, there is a bug, and the entries show which transaction caused it.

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

Asha's balance is 400 (entry 5), Ravi's is 300, the platform's is -700. -700 + 400 + 300 = 0. And Asha's support ticket now has an answer: entries 2 and 5.

## Entries are never changed

The ledger is append-only. A mistake is fixed with a new transaction that moves the money back (a reversal), never by editing or deleting an old entry. The database can enforce this for the application user:

```sql
REVOKE UPDATE, DELETE ON ledger_entry, transaction FROM wallet_app;
```

## The transfer, with a ledger

Everything from chapters 3 to 6 stays: one transaction, idempotency key first, account rows locked in id order. What changes is the write: instead of two `UPDATE`s, we insert one `transaction` row and two `ledger_entry` rows.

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

The lock is still on the `account` row, even though we never update it. That matters: the latest-entry read in step 3 is only safe because nobody else can be between steps 3 and 5 for the same account. It also covers a brand new account with no entries yet. There is no entry row to lock, but there is always an account row.

`wallet-service` still updates a balance column. This is how its `transferAmount` changes for the ledger. It is a draft, not yet in the code:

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

These are read-only queries. They run after every load test and, later, continuously (chapter 11).

## What it costs

| | Balance column | Ledger |
|---|---|---|
| Writes per transfer | 2 updates | 3 inserts |
| Read a balance | 1 row by primary key | 1 row by index (`account_id, seq DESC`) |
| History | none | full |
| Find a bug | impossible | which transaction, which entry |
| Storage | fixed | grows forever (chapter 9) |

## What is next

Look at the top ups. Every one of them debits the **same** account, the platform. And every transfer locks its accounts. So every top up in the whole system now waits for the same row lock.

Next: [[08 - Hot Accounts]]
