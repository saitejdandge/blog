# 1. The Problem

We need a wallet. People have accounts, keep money in them and send money to each other. The platform can add money to an account (a top up), for example when someone pays in with a card.

```
   Platform ── adds 500 ──▶ Asha ── sends 100 ──▶ Ravi

   Asha has 400        Ravi has 100
```

It sounds like a CRUD app with one number per account. It is, until two things happen at the same time, or a network call fails at the wrong moment. This series is about those moments.

## What users need

| # | What | Who | Input | Output |
|---|---|---|---|---|
| 1 | Create an account, with an optional starting balance | User | name, amount | account id |
| 2 | See an account and its balance | User | account id | name, balance |
| 3 | Send money to another account | User | sender, receiver, amount | result |
| 4 | Top up an account | Platform | account id, amount | result |
| 5 | See the history of an account | User | account id, page | list of movements |

## Rules

* Money is a whole number in the smallest unit (paise, cents). Never a float.
* An amount is more than zero.
* An account cannot send money to itself. Both accounts must exist.
* A user cannot send more than they have.
* A transfer happens fully or not at all.

## What "correct" means

These must hold at every moment, under any load, after any crash:

| # | Invariant |
|---|---|
| 1 | Money is never created or lost by a transfer. The total before equals the total after |
| 2 | No user account goes below zero |
| 3 | One request from the user moves money at most once, even if it is sent many times |
| 4 | We can explain every balance: which movements made it what it is |

Speed matters too, but a fast wallet that loses money is worse than a slow one. Every chapter checks these invariants first, then looks at speed.

## Not in scope

Login, permissions, currencies, fees and refunds.

## What is next

We build the simplest service that meets the requirements, and see how long it survives.

Next: [[02 - A Simple Wallet]]
