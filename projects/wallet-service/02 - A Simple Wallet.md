# 2. A Simple Wallet

Our first implementation should be boring. If we cannot explain the small version, adding Kafka and partitioning will not save us later.

So let us begin with one table and one number per account.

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

A transfer reads both rows, checks that the sender has enough, and writes the two new amounts. There is nothing mysterious here. That is exactly why it is a useful starting point.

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

The service layer checks the request. The repository talks to Postgres. We will keep that boundary through the series, even as the repository grows more careful.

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

It works. Asha sends 100 to Ravi; Asha has 400 and Ravi has 100. The endpoint returns success, the tests pass, and for a moment this looks like the whole problem.

## The first crack: what if the service stops halfway?

There is an assumption hiding in the code: what makes the two updates a single operation?

JDBC starts in **autocommit** mode. Each statement is its own transaction and is saved as soon as it runs. That means the two updates are not a pair from the database's point of view. They are two separate promises.

```sql
UPDATE accounts SET amount = 400 WHERE id = 1;
UPDATE accounts SET amount = 100 WHERE id = 2;
```

```mermaid
sequenceDiagram
    participant S as wallet-service
    participant DB as Postgres
    S->>DB: UPDATE Asha = 400
    Note over DB: saved at once (autocommit)
    Note over S: crash, dropped connection or restart
    S--xDB: UPDATE Ravi = 100 (never runs)
    Note over DB: Asha 400, Ravi 0. 100 is gone
```

| | Before | After the crash |
|---|---|---|
| Asha | 500 | 400 |
| Ravi | 0 | 0 |
| Total | 500 | **400** |

One hundred has disappeared. Invariant 1 is broken, and the database has no history to tell us which transfer caused it.

The crash does not need to be dramatic. A pod restart during a deploy, an out-of-memory kill, or a network blip between the service and Postgres is enough.

## The first lesson

The two updates are really one business action. They must be saved together or not at all.

That is what a database transaction is for. We will add one, and then discover that atomicity solves only the first problem.

Next: [[03 - Transactions and Isolation]]
