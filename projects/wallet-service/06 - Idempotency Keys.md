# 6. Idempotency Keys

We now know the awkward truth about a payment API: the caller can be unsure whether the payment happened, while the server may already know that it did.

The answer is an idempotency key. The name sounds abstract, but the idea is simple: “This key identifies this one payment. If you see it again, show me what happened the first time.”

## The contract we make with the client

* The client creates a new UUID for each payment the user starts, and sends it as the `Idempotency-Key` header.
* On a retry of that payment, the client sends the **same** key.
* The server runs the transfer once per key. Every later request with that key gets the first answer back.

```
 POST /accounts/transfer
 Idempotency-Key: 9f1c2a4e-5b7d-4e3a-8c21-0d6f4b2e7a11
 { "senderId": 1, "receiverId": 2, "amount": 100 }
```

## Where the key lives

```sql
CREATE TABLE idempotency_keys (
    idem_key        UUID PRIMARY KEY,
    request_hash    VARCHAR(64) NOT NULL,      -- SHA-256 of sender:receiver:amount
    response_status INT         NOT NULL DEFAULT 0,
    response_body   TEXT        NOT NULL DEFAULT '',
    created_at      TIMESTAMP   NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

The important decision is where we save the key. It must be saved **in the same database transaction as the money**.

That gives us a clean promise: either the key and the transfer exist together, or neither exists. There is no dangerous middle state where the money moved but the key was lost.

A cache like Redis, sitting beside the database, cannot give us that promise by itself. The key and the transfer would be two separate writes. A crash between them would bring the double payment back.

## What happens when a request arrives

```
 BEGIN
 1. INSERT the key ... ON CONFLICT DO NOTHING
      inserted?        new request, continue
      already there?   same request hash:   return the stored answer, COMMIT, move nothing
                       other request hash:  409, the key was reused for a different payment
 2. lock both account rows, lowest id first          (chapter 4)
 3. check: both exist, enough money
      fails?           store the error (404 / 422) under the key, COMMIT, answer
 4. update both balances
 5. store the answer (202 + body) under the key
 COMMIT                                               money and key together
```

## The code behind the promise

From `AccountRepository.kt` in `wallet-service`:

```kotlin
private const val INSERT_KEY = """
    INSERT INTO IDEMPOTENCY_KEYS (IDEM_KEY, REQUEST_HASH, RESPONSE_STATUS, RESPONSE_BODY)
    VALUES (?, ?, 0, '')
    ON CONFLICT (IDEM_KEY) DO NOTHING
"""
private const val SELECT_KEY =
    "SELECT REQUEST_HASH, RESPONSE_STATUS, RESPONSE_BODY FROM IDEMPOTENCY_KEYS WHERE IDEM_KEY = ?"
private const val SAVE_RESULT =
    "UPDATE IDEMPOTENCY_KEYS SET RESPONSE_STATUS = ?, RESPONSE_BODY = ? WHERE IDEM_KEY = ?"
```

```kotlin
dataSource.connection.use { connection ->
    connection.autoCommit = false
    try {
        // A concurrent retry waits for the first transaction, then sees the conflict.
        val inserted = insertIdempotencyKey(connection, idempotencyKey, requestHash)
        if (inserted == 0) {
            val stored = loadIdempotencyKey(connection, idempotencyKey)
                ?: throw IllegalStateException("Idempotency record disappeared")
            if (stored.requestHash != requestHash) {
                throw IdempotencyKeyReuseException(
                    "Idempotency-Key was already used for a different transfer"
                )
            }
            connection.commit()
            return@use stored.toTransferResult()
        }

        // Lock both rows, lowest id first, so A->B and B->A cannot deadlock.
        val accounts = lockAccounts(connection, senderId, receiverId)
        val sender = accounts[senderId]
        if (sender == null) {
            val result = TransferResult(404, "404: Account $senderId not found")
            saveIdempotencyResult(connection, idempotencyKey, result)
            connection.commit()
            return@use result
        }
        // ... same for the receiver, then the balance check stores a 422 the same way

        val newSender = sender.copy(amount = sender.amount - amount)
        val newReceiver = receiver.copy(amount = receiver.amount + amount)
        updateAmount(connection, newSender)
        updateAmount(connection, newReceiver)

        val response = TransferAmountResponse(senderAccount = newSender, receiverAccount = newReceiver)
        val result = TransferResult(statusCode = 202, body = Json.encodeToString(response), response = response)
        saveIdempotencyResult(connection, idempotencyKey, result)

        // The money and the idempotency result are committed together.
        connection.commit()
        result
    } catch (error: Throwable) {
        connection.rollback()
        throw error
    }
}
```

The request hash catches a client bug: the same key must not be reused for a different payment.

```kotlin
private fun requestHash(request: TransferAmountRequest): String {
    val canonicalRequest = "${request.senderId}:${request.receiverId}:${request.amount}"
    return MessageDigest.getInstance("SHA-256")
        .digest(canonicalRequest.toByteArray())
        .joinToString("") { "%02x".format(it) }
}
```

The service layer refuses requests without a valid key before any database work:

```kotlin
val keyText = idempotencyKey?.trim()
require(!keyText.isNullOrEmpty()) { "Idempotency-Key header is required" }
val key = runCatching { UUID.fromString(keyText) }
    .getOrElse { throw IllegalArgumentException("Idempotency-Key must be a UUID") }
```

## Let us walk through the cases

| Case | What happens |
|---|---|
| New key | runs the transfer, stores the answer with it |
| Retry after success | the insert does nothing, the stored 202 is returned. No money moves |
| Retry after a rule error (404, 422) | the stored error is returned. To try again for real, the client uses a new key |
| Same key, different body | 409 Conflict |
| Crash or unexpected error (500) | everything rolls back, the key too. The retry runs as a new request, which is correct because nothing happened |
| Two copies arrive at the same moment | see below |

### Two copies at the same moment

```sql
BEGIN;
INSERT INTO idempotency_keys (idem_key, request_hash, response_status, response_body)
VALUES (:idem_key, :request_hash, 0, '')
ON CONFLICT (idem_key) DO NOTHING;
-- 0 rows inserted: SELECT the stored answer, COMMIT, return it
SELECT id, amount FROM accounts WHERE id IN (:sender, :receiver) ORDER BY id FOR UPDATE;
UPDATE accounts SET amount = amount - :amount WHERE id = :sender;
UPDATE accounts SET amount = amount + :amount WHERE id = :receiver;
UPDATE idempotency_keys SET response_status = 202, response_body = :response WHERE idem_key = :idem_key;
COMMIT;
```

```mermaid
sequenceDiagram
    participant C1 as Copy 1
    participant DB as Postgres
    participant C2 as Copy 2
    C1->>DB: BEGIN, INSERT key
    DB-->>C1: inserted
    C2->>DB: BEGIN, INSERT key
    Note over C2,DB: waits, copy 1 has not committed the same key yet
    C1->>DB: lock, check, update, store answer
    C1->>DB: COMMIT
    DB-->>C2: key already exists, 0 rows inserted
    C2->>DB: SELECT key
    DB-->>C2: stored 202, same hash
    C2->>DB: COMMIT
    Note over C2: returns the stored 202, moves no money
```

The primary key on `idem_key` makes the second insert wait for the first transaction. If copy 1 commits, copy 2 returns the stored answer. If copy 1 rolls back, copy 2's insert succeeds and runs the transfer itself.

There is no window in which both copies move the money.

### What the stored answer means

A retry returns the answer from the first attempt, even if the balances have changed since then. That response is a **receipt**, not a promise that the balance is still current. A client that wants the current balance asks the balance endpoint.

## A few details we should not forget

| Practice | Why |
|---|---|
| Keys expire (24 hours is common, up to a few days) | the table would grow forever. Clients only retry for minutes or hours |
| Scope keys per client once there is login (`PRIMARY KEY (client_id, idem_key)`) | one client must not be able to read another's stored answer by guessing a key |
| When money comes from outside, use the outside id as the key | for a top up from a card payment, the payment provider's id is the natural key. A webhook delivered twice then tops up once |
| Do not store a key for 500 errors | a 500 is not a decision. The retry should run |

## The new support ticket

Money now moves once per payment. Then a support ticket arrives:

> “My balance is 400. It should be 500. Where did my 100 go?”

We look at the `accounts` table. It says 400. That is all it can say. Every `UPDATE` overwrote the number that came before it.

Idempotency stopped us from paying twice. It did not give us a history.

Next: [[07 - The Ledger]]
