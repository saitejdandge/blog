# Requirements  
  
What the service must do.  
  
## Product  
  
### What it is  
  
A small wallet service. People have accounts, hold money in them, and send money to each other. The platform can add money into the system.  
  
### What users need  
  
Users need to:  
  
* create an account  
* receive money from the platform  
* send money to another account  
* check their balance  
* view their money movement history  
  
### Example  
  
```  
   Platform ── adds 500 ──▶ Asha ── sends 100 ──▶ Ravi  
   Asha has 400        Ravi has 100```  
  
1. The platform adds money to Asha's account (top up).  
2. Asha sends some of it to Ravi (transfer).  
3. Asha and Ravi can look at their balance and their history.  
  
## Words

| Word | Meaning |
| --- | --- |
| Account | Holds money. Has a name and a balance. |
| Transfer | Money moves from one account to another. |
| Top up | The platform adds money to an account. |
| Transaction | One money movement: a transfer or a top up. |

```mermaid
flowchart LR
  subgraph before [Before]
    beforeA["A: 500"] -->|"sends 100"| beforeB["B: 200"]
  end
  subgraph after [After]
    afterA["A: 400"]
    afterB["B: 300"]
  end
```
  
## Functional requirements and access patterns  
  
| ID | What it must do | Who | Type | Input | Output |
| --- | --- | --- | --- | --- | --- |
| 1 | Create an account, optional starting balance | User | Write | name, starting balance (or 0) | account id |
| 2 | See an account | User | Read | account id | name, account id |
| 3 | See a balance | User | Read | account id | balance |
| 4 | Transfer money to another account | User | Write | sender id, receiver id, amount | transaction id |
| 5 | Top up an account | Platform | Write | account id, amount | transaction id |
| 6 | See the history of an account, newest first, in pages | User | Read | account id, how many, from where | amount, in or out, other account, time |
| 7 | See one transaction | User | Read | transaction id | sender, receiver, amount, time |
  
## Rules
  
* Money is a whole number in the smallest unit. An amount is more than zero.  
* An account cannot send money to itself. Both accounts must exist.  
* A user account cannot send more than its balance. The platform account can go below zero.  
* A transfer happens fully or not at all.  
* History is never changed or deleted.  
  
## Not in scope  
  
Login and permissions, other currencies, refunds, fees.