# 5. Retries and Double Payments

The locking design kept the money correct. It also gave us a queue.

That queue creates the next story. A client waits for a response, the request waits for a database connection, and eventually somebody on the client side decides it has waited long enough.

## A timeout does not mean “not done”

A transfer crosses several hops. It can fail at any of them:

```mermaid
flowchart LR
    Phone -->|1 request| LB[Load balancer]
    LB -->|2 request| Svc[wallet-service]
    Svc -->|3 SQL| PG[(Postgres)]
    PG -->|4 COMMIT done| Svc
    Svc -->|5 answer| LB
    LB -->|6 answer| Phone
```

| Fails at | Money moved? |
|---|---|
| 1, 2: request never reaches the service | no |
| 3: service cannot reach the database | no |
| 4: Postgres crashes before the commit is durable | no |
| 5, 6: commit done, the answer is lost on the way back | **yes** |
| the client stops waiting while the request sits in a queue | **maybe**, it may commit later |

From the phone, all of these look the same: no answer, or a timeout. The phone cannot tell the difference between “the transfer never happened” and “the transfer happened, but the answer got lost.”

## Retries come from everywhere

Of course the client retries. That is what reliable software is supposed to do:

* the mobile app retries on timeout, or when the network comes back,
* the user taps "Pay" again because nothing happened,
* an HTTP library or a load balancer retries a request that timed out,
* a background job or a Kafka consumer processes the same message again after a restart.

Retrying is the right thing to do. Without retries, every network blip becomes a failed payment and the user has to try again by hand.

The service therefore has to make retries safe. Telling everyone not to retry is not a reliability strategy.

## The moment we pay twice

```sql
BEGIN;
SELECT id, amount FROM accounts WHERE id IN (:sender, :receiver) ORDER BY id FOR UPDATE;
UPDATE accounts SET amount = amount - :amount WHERE id = :sender;
UPDATE accounts SET amount = amount + :amount WHERE id = :receiver;
COMMIT;
```

```mermaid
sequenceDiagram
    participant P as Phone
    participant S as wallet-service
    participant DB as Postgres
    P->>S: POST transfer 100
    S->>DB: lock, check, update, COMMIT
    Note over DB: Asha -100, Ravi +100
    S--xP: 202 lost on the way back
    Note over P: timeout, no answer
    P->>S: POST transfer 100 (retry)
    S->>DB: lock, check, update, COMMIT
    Note over DB: Asha -100, Ravi +100 again
    S-->>P: 202
```

Asha wanted to send 100 once. She sent 200.

This is an uncomfortable failure because most of our safeguards still look healthy. No money was created. No account went negative. The database did exactly what it was told—twice.

Only invariant 3 broke: one user action should move money at most once.

## We have already seen a version of this

In the 20,000 user load test from chapter 4:

| Measure | Value |
|---|---|
| Requests sent | 52,342 |
| Requests the client gave up on (timeout or error) | 20,280 |
| Transfers saved in the database, but the client saw a failure | **5,888** |

The test script finds this by comparing the receiver's final balance with the number of 202 answers.

The k6 script did not retry. A real client would have retried those 5,888 requests. Without another safeguard, each retry would have been a second payment.

## The tempting fixes are not fixes

| Idea | Why not |
|---|---|
| Never retry | every blip becomes a failed payment, and the user retries by hand anyway |
| Refuse a transfer with the same sender, receiver and amount within a minute | two identical payments can be real (two coffees). A retry after the minute still pays twice |
| Ask the client to check the balance before retrying | another transfer may have changed the balance in between; it is a guess |
| Make the service faster so it never times out | timeouts also come from the network; you cannot remove them all |

The server cannot tell a retry from a new payment by looking at the request body. Two genuine purchases can have the same sender, receiver and amount.

Only the client knows, “This is the same payment I tried before.” So the client needs a way to tell us that.

## The next piece of the story

The client will create one unique key for each payment attempt. Every retry of that attempt will carry the same key, and the server will remember what happened under it.

Next: [[06 - Idempotency Keys]]
