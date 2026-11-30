# 5. Retries and Double Payments

## A timeout does not mean "not done"

A transfer crosses several hops. It can fail at any of them:

```
 Phone ──1──▶ Load balancer ──2──▶ wallet-service ──3──▶ Postgres
   ▲                                     │                  │
   └─────────────6───────────────────────┴──────5───────────4 COMMIT
```

| Fails at | Money moved? |
|---|---|
| 1, 2: request never reaches the service | no |
| 3: service cannot reach the database | no |
| 4: Postgres crashes before the commit is durable | no |
| 5, 6: commit done, the answer is lost on the way back | **yes** |
| the client stops waiting while the request sits in a queue | **maybe**, it may commit later |

From the phone, all of these look the same: no answer, or a timeout. The client cannot tell "never happened" from "happened, but I did not hear about it".

## Retries come from everywhere

The client is not the only one who retries:

* the mobile app retries on timeout, or when the network comes back,
* the user taps "Pay" again because nothing happened,
* an HTTP library or a load balancer retries a request that timed out,
* a background job or a Kafka consumer processes the same message again after a restart.

Retrying is the right thing to do for reliability. Without retries, every network blip is a failed payment. So the service has to make retries safe, not prevent them.

## The double payment

```
 Phone                         wallet-service                 Postgres

 POST transfer 100 ──────────▶ lock, check, update ─────────▶ COMMIT  (Asha -100, Ravi +100)
                    ◀── X ──── 202 lost on the way back
 timeout...
 POST transfer 100 ──────────▶ lock, check, update ─────────▶ COMMIT  (Asha -100, Ravi +100)
                    ◀───────── 202
```

Asha wanted to send 100 once. She sent 200. Every invariant from chapter 3 and 4 still holds: no money was created, no account went negative. The database did exactly what it was told, twice. Invariant 3, "one request moves money at most once", is the one that broke.

## We already saw it happen

In the 20,000 user load test from chapter 4:

| Measure | Value |
|---|---|
| Requests sent | 52,342 |
| Requests the client gave up on (timeout or error) | 20,280 |
| Transfers saved in the database, but the client saw a failure | **5,888** |

The test script counts this by comparing the receiver's final balance with the number of 202 answers.

The k6 script did not retry. A real client would have retried those 5,888, and each retry would have been a second payment.

## Ideas that do not work

| Idea | Why not |
|---|---|
| Never retry | every blip becomes a failed payment, and the user retries by hand anyway |
| Refuse a transfer with the same sender, receiver and amount within a minute | two identical payments can be real (two coffees). A retry after the minute still pays twice |
| Ask the client to check the balance before retrying | another transfer may have changed the balance in between; it is a guess |
| Make the service faster so it never times out | timeouts also come from the network; you cannot remove them all |

The server cannot tell a retry from a new payment by looking at the request body. Only the client knows "this is the same payment I tried before". So the client must say so.

## What is next

The client sends a unique key per payment, and sends the same key on every retry. The server remembers keys it has seen.

Next: [[06 - Idempotency Keys]]
