# Data Modelling  
  
## The idea  
  
Every money movement is written twice: a **debit** on the account the money leaves, and a **credit** on the account it arrives in.  
  
Top up money comes from a special **platform account**, so money never appears from nowhere. All balances, including the platform's, always add up to 0.  
  
## Tables

```mermaid
erDiagram
  TRANSACTION ||--|{ LEDGER_ENTRY : contains
  ACCOUNT ||--o{ LEDGER_ENTRY : has

  TRANSACTION {
    VARCHAR_36 id PK
    VARCHAR_20 type
    TIMESTAMP created_at
  }

  ACCOUNT {
    INT id PK
    VARCHAR_255 name
    VARCHAR_20 type
  }

  LEDGER_ENTRY {
    BIGINT id PK
    VARCHAR_36 transaction_id FK
    INT account_id FK
    VARCHAR_10 direction
    BIGINT amount
    BIGINT seq
    BIGINT balance_after
    TIMESTAMP created_at
  }
```

| Table | Column | Type | Constraint / meaning |
| --- | --- | --- | --- |
| `transaction` | `id` | `VARCHAR(36)` | Primary key |
| `transaction` | `type` | `VARCHAR(20)` | `TRANSFER` or `TOP_UP` |
| `transaction` | `created_at` | `TIMESTAMP` | Defaults to the current time |
| `account` | `id` | `INT` | Primary key |
| `account` | `name` | `VARCHAR(255)` | Account name |
| `account` | `type` | `VARCHAR(20)` | `USER` or `PLATFORM` |
| `ledger_entry` | `id` | `BIGINT` | Primary key |
| `ledger_entry` | `transaction_id` | `VARCHAR(36)` | Foreign key to `transaction.id` |
| `ledger_entry` | `account_id` | `INT` | Foreign key to `account.id` |
| `ledger_entry` | `direction` | `VARCHAR(10)` | `DEBIT` or `CREDIT` |
| `ledger_entry` | `amount` | `BIGINT` | Greater than zero |
| `ledger_entry` | `seq` | `BIGINT` | Unique per account |
| `ledger_entry` | `balance_after` | `BIGINT` | Account balance after the entry |
| `ledger_entry` | `created_at` | `TIMESTAMP` | Defaults to the current time |
  
* PK is the primary key and FK is a foreign key. Every column is not null.  
* One transaction has many entries (always two). One account has many entries.  
* `seq` counts an account's entries as 1, 2, 3 and so on, and is never repeated for one account.  
* Entries are only added, never changed or deleted.  
  
## Example  
  
Top up A with 500, top up B with 200, then A sends B 100.  
  
**account**  
  
| id | name     | type     |  
|----|----------|----------|  
| 1  | Platform | PLATFORM |  
| 2  | A        | USER     |  
| 3  | B        | USER     |  
  
**transaction**  
  
| id | type     |  
|----|----------|  
| T1 | TOP_UP   |  
| T2 | TOP_UP   |  
| T3 | TRANSFER |  
  
**ledger_entry**  
  
| id | transaction_id | account_id | direction | amount | seq | balance_after |  
|----|----------------|------------|-----------|--------|-----|---------------|  
| 1  | T1             | 1 Platform | DEBIT     | 500    | 1   | -500          |  
| 2  | T1             | 2 A        | CREDIT    | 500    | 1   | 500           |  
| 3  | T2             | 1 Platform | DEBIT     | 200    | 2   | -700          |  
| 4  | T2             | 3 B        | CREDIT    | 200    | 1   | 200           |  
| 5  | T3             | 2 A        | DEBIT     | 100    | 2   | 400           |  
| 6  | T3             | 3 B        | CREDIT    | 100    | 2   | 300           |  
  
* A's balance is `balance_after` of its latest entry (highest `seq`): **400**.  
* B's balance is **300**, and the platform's is **-700**.  
* Check: -700 + 400 + 300 = 0.  
  
## Access patterns  
  
The numbers are the requirements in `1-requirements.md`. `?` is a value that is passed in.  
  
### 1. Create account (write)  
  
```sql  
INSERT INTO account (name, type) VALUES (?, 'USER');  
-- if the starting balance is more than 0, also run pattern 5 (top up)  
```  
  
### 2. Get account (read)  
  
```sql  
SELECT id, name FROM account WHERE id = ? AND type = 'USER';  
```  
  
### 3. Get balance (read)  
  
```sql  
SELECT balance_after  
FROM ledger_entry  
WHERE account_id = ?  
ORDER BY seq DESC  
LIMIT 1;  
-- no row means the balance is 0  
```  
  
### 4. Transfer money (write)  
  
All steps run in one database transaction. If any step fails, nothing is saved.  
  
```sql  
-- 1. latest entry of the sender and of the receiver (balance and seq)  
SELECT seq, balance_after FROM ledger_entry  
WHERE account_id = ? ORDER BY seq DESC LIMIT 1;  
-- if the sender's balance is less than the amount, stop  
  
-- 2. the event  
INSERT INTO transaction (id, type) VALUES (?, 'TRANSFER');  
  
-- 3. sender: seq = last seq + 1, balance_after = balance - amount  
INSERT INTO ledger_entry (transaction_id, account_id, direction, amount, seq, balance_after)  
VALUES (?, ?, 'DEBIT', ?, ?, ?);  
  
-- 4. receiver: seq = last seq + 1, balance_after = balance + amount  
INSERT INTO ledger_entry (transaction_id, account_id, direction, amount, seq, balance_after)  
VALUES (?, ?, 'CREDIT', ?, ?, ?);  
  
-- 5. COMMIT  
```  
  
If two transfers use the same `seq` for one account, the unique `(account_id, seq)` makes the database reject one of them.  
  
### 5. Top up (write)  
  
The same as a transfer, with two differences: the type is `TOP_UP`, and the platform account is the one debited, with no balance check.  
  
### 6. Get history (read)  
  
```sql  
SELECT e.transaction_id, t.type, e.direction, e.amount,  
       o.account_id AS other_account_id, t.created_at
FROM ledger_entry e
JOIN transaction t  ON t.id = e.transaction_id  
JOIN ledger_entry o ON o.transaction_id = e.transaction_id  
                   AND o.account_id <> e.account_id
WHERE e.account_id = ?
ORDER BY e.seq DESC  
LIMIT ? OFFSET ?;  
```  
  
### 7. Get one transaction (read)  
  
```sql  
SELECT t.id, t.type, t.created_at,  
       e.account_id, e.direction, e.amount
FROM transaction t
JOIN ledger_entry e ON e.transaction_id = t.id  
WHERE t.id = ?;  
```