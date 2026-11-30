# 2. A Simple Wallet

Start with the smallest thing that could work: one table, one number per account.

## The table

```sql
CREATE TABLE accounts (
    id     SERIAL PRIMARY KEY,
    name   VARCHAR(255),
    amount BIGINT
);
```

| id | name | amount |
|----|------|--------|
| 1  | Asha | 500    |
| 2  | Ravi | 0      |

A transfer reads both rows, checks the sender has enough, and writes the two new amounts.

## The service

```
 Client
   │  POST /accounts/transfer  { senderId, receiverId, amount }
   ▼
 Routing        reads the request, sends the answer
   │
   ▼
 AccountService checks the input (amount > 0, sender != receiver)
   │
   ▼
 AccountRepository  reads and writes Postgres
   │
   ▼
 Postgres (through a connection pool)
```

The service layer only checks the input. The repository does the work. This split stays the same for the whole series.

```kotlin
class AccountService(private val accountRepository: AccountRepository) {

    suspend fun transferAmount(request: TransferAmountRequest): TransferResult {
        require(request.amount > 0) { "Amount must be more than zero" }
        require(request.senderId != request.receiverId) {
            "Sender and receiver must be different accounts"
        }
        return accountRepository.transferAmount(request)
    }
}
```

## The first transfer

```kotlin
private const val SELECT_ACCOUNT = "SELECT id, name, amount FROM accounts WHERE id = ?"
private const val UPDATE_AMOUNT  = "UPDATE accounts SET amount = ? WHERE id = ?"

suspend fun transferAmount(request: TransferAmountRequest): TransferResult =
    withContext(Dispatchers.IO) {
        dataSource.connection.use { connection ->
            val sender = findAccount(connection, request.senderId)
                ?: return@use TransferResult(404, "404: Account ${request.senderId} not found")
            val receiver = findAccount(connection, request.receiverId)
                ?: return@use TransferResult(404, "404: Account ${request.receiverId} not found")

            if (sender.amount < request.amount) {
                return@use TransferResult(422, "422: Account ${sender.accountId} has ${sender.amount}")
            }

            updateAmount(connection, sender.copy(amount = sender.amount - request.amount))
            updateAmount(connection, receiver.copy(amount = receiver.amount + request.amount))
            TransferResult(202, "ok")
        }
    }
```

It works. Asha sends 100 to Ravi, Asha has 400, Ravi has 100. Tests pass.

## The first crack: what if we stop halfway?

JDBC starts in **autocommit** mode: every statement is its own transaction and is saved the moment it runs. So the two updates are saved one by one.

```
 UPDATE accounts SET amount = 400 WHERE id = 1   saved
 ------ the service crashes, or the connection drops, or Postgres restarts ------
 UPDATE accounts SET amount = 100 WHERE id = 2   never runs
```

| | Before | After the crash |
|---|---|---|
| Asha | 500 | 400 |
| Ravi | 0 | 0 |
| Total | 500 | **400** |

100 is gone. Invariant 1 is broken, and nothing in the database tells us it happened.

The crash does not need to be dramatic. A pod restart during a deploy, an out-of-memory kill or a network blip between the service and the database is enough.

## What is next

The two updates must be saved together or not at all. That is what a database transaction is for.

Next: [[03 - Transactions and Isolation]]
