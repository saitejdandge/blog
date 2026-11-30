# 6. Idempotency Keys

An operation is **idempotent** if doing it twice has the same effect as doing it once. A transfer is not idempotent by nature. We make it idempotent with a key.

## The contract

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

The important decision: the key is saved **in the same database transaction as the money**. So either both the key and the transfer exist, or neither does. There is no moment where money moved but the key is missing, or the key exists but money did not move.

A cache like Redis next to the database cannot give this promise. The key and the transfer would be two separate writes, and a crash between them brings back the double payment.

## The flow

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

## The code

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

The request hash catches a client bug: the same key sent with a different body.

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

## Every case

| Case | What happens |
|---|---|
| New key | runs the transfer, stores the answer with it |
| Retry after success | the insert does nothing, the stored 202 is returned. No money moves |
| Retry after a rule error (404, 422) | the stored error is returned. To try again for real, the client uses a new key |
| Same key, different body | 409 Conflict |
| Crash or unexpected error (500) | everything rolls back, the key too. The retry runs as a new request, which is correct because nothing happened |
| Two copies arrive at the same moment | see below |

### Two copies at the same moment

```
 Copy 1                                   Copy 2

 BEGIN                                    BEGIN
 INSERT key   -> inserted
                                          INSERT key   waits: copy 1 has not committed the same key yet
 lock, check, update, store answer
 COMMIT
                                          the insert sees the committed key -> does nothing (0 rows)
                                          SELECT key -> stored 202, same hash
                                          COMMIT, return the stored 202
```

The primary key on `idem_key` makes the second insert wait for the first transaction. If copy 1 commits, copy 2 returns the stored answer. If copy 1 rolls back, copy 2's insert succeeds and copy 2 runs the transfer. There is no window where both run.

### What the stored answer means

A retry returns the answer from the first time, even if balances changed since. It is a **receipt** of what happened, not the current balance. A client that wants the current balance calls the balance endpoint.

## Practices

| Practice | Why |
|---|---|
| Keys expire (24 hours is common, up to a few days) | the table would grow forever. Clients only retry for minutes or hours |
| Scope keys per client once there is login (`PRIMARY KEY (client_id, idem_key)`) | one client must not be able to read another's stored answer by guessing a key |
| When money comes from outside, use the outside id as the key | for a top up from a card payment, the payment provider's id is the natural key. A webhook delivered twice then tops up once |
| Do not store a key for 500 errors | a 500 is not a decision. The retry should run |

## What is next

Money now moves exactly once per payment. Then a support ticket arrives: "My balance is 400, it should be 500. Where did my 100 go?"

We look at the `accounts` table. It says 400. That is all it can say. Every `UPDATE` overwrote the number before it. There is no history.

Next: [[07 - The Ledger]]
