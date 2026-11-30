# 1. The Problem

Let us start with a small request that sounds almost too easy: “Can we build a wallet?”

People should have accounts, keep money in them and send money to each other. The platform should also be able to add money to an account when, for example, someone pays with a card.

```
   Platform ── adds 500 ──▶ Asha ── sends 100 ──▶ Ravi

   Asha has 400        Ravi has 100
```

The first version sounds like a CRUD app with one number per account. That is not an unreasonable place to begin. The trouble starts when two things happen at once, or when the network fails at exactly the wrong moment.

Those are the moments we will follow through this series.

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

## Before we write code: what does “correct” mean?

Before choosing tables or frameworks, let us write down what we refuse to compromise on. These properties must hold under load and after a crash:

| # | Invariant |
|---|---|
| 1 | Money is never created or lost by a transfer. The total before equals the total after |
| 2 | No user account goes below zero |
| 3 | One request from the user moves money at most once, even if it is sent many times |
| 4 | We can explain every balance: which movements made it what it is |

Speed matters, of course. But a fast wallet that loses money is worse than a slow one. We will check correctness first and measure speed only after the money is safe.

## Not in scope

Login, permissions, currencies, fees and refunds.

## Our first attempt

Now that we know what “correct” means, we can make a deliberately modest first attempt: one table, one balance, and two updates per transfer.

It will work in the happy-path demo. Then we will find out how quickly a happy-path demo stops being enough.

Next: [[02 - A Simple Wallet]]
