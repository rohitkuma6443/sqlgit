# **SQL Transactions in MySQL**

A **Transaction** is a group of SQL statements executed as one single unit of work.

A transaction ensures that either all operations are completed successfully or the changes are cancelled.

We will learn transactions using a practical **Banking Database**.

## **1. Create Database**

```
CREATE DATABASE bank_db;

USE bank_db;
```

## **2. Create Accounts Table**

```
CREATE TABLE accounts (
    account_id INT PRIMARY KEY,
    account_holder VARCHAR(50),
    balance DECIMAL(10,2)
);
```

Insert sample data:

```
INSERT INTO accounts VALUES
(101, 'Rohit', 20000),
(102, 'Amit', 15000),
(103, 'Priya', 30000),
(104, 'Neha', 25000);
```

Check records:

```
SELECT * FROM accounts;
```

| account_id | account_holder | balance |
| ---------- | -------------- | ------- |
| 101        | Rohit          | 20000   |
| 102        | Amit           | 15000   |
| 103        | Priya          | 30000   |
| 104        | Neha           | 25000   |

## **3. Why Do We Need Transactions?**

Suppose Rohit wants to transfer ₹5,000 to Amit.

Two operations are required:

1. Deduct ₹5,000 from Rohit's account.
2. Add ₹5,000 to Amit's account.

What happens if the first operation succeeds but the second operation fails?

Rohit loses ₹5,000, but Amit does not receive it.

**Transactions solve this problem.**

## **4. START TRANSACTION**

`START TRANSACTION` begins a new transaction.

```
START TRANSACTION;
```

After starting a transaction, we can execute multiple SQL statements.

## **5. COMMIT**

`COMMIT` permanently saves the changes made in the transaction.

### **Example: Transfer ₹5,000**

```
START TRANSACTION;

UPDATE accounts
SET balance = balance - 5000
WHERE account_id = 101;

UPDATE accounts
SET balance = balance + 5000
WHERE account_id = 102;

COMMIT;
```

Check the result:

```
SELECT * FROM accounts;
```

| Account Holder | Previous Balance | New Balance |
| -------------- | ---------------- | ----------- |
| Rohit          | 20000            | 15000       |
| Amit           | 15000            | 20000       |

Both operations are saved.

## **6. ROLLBACK**

`ROLLBACK` cancels all uncommitted changes made in the current transaction.

### **Example**

Suppose Rohit wants to transfer ₹3,000 to Amit, but the transaction must be cancelled.

```
START TRANSACTION;

UPDATE accounts
SET balance = balance - 3000
WHERE account_id = 101;

UPDATE accounts
SET balance = balance + 3000
WHERE account_id = 102;

ROLLBACK;
```

Check the balance:

```
SELECT * FROM accounts;
```

The balances remain:

| Account Holder | Balance |
| -------------- | ------- |
| Rohit          | 15000   |
| Amit           | 20000   |

The transfer was cancelled.

**Difference:**

| COMMIT                    | ROLLBACK                    |
| ------------------------- | --------------------------- |
| Saves changes             | Cancels uncommitted changes |
| Changes remain saved      | Changes are undone          |
| Completes the transaction | Aborts the transaction      |

## **7. SAVEPOINT**

A `SAVEPOINT` creates a temporary checkpoint inside a transaction.

We can roll back to that checkpoint without cancelling the entire transaction.

### **Example**

```
START TRANSACTION;

UPDATE accounts
SET balance = balance - 2000
WHERE account_id = 101;

SAVEPOINT sp1;

UPDATE accounts
SET balance = balance + 2000
WHERE account_id = 102;

SAVEPOINT sp2;

UPDATE accounts
SET balance = balance + 1000
WHERE account_id = 103;

ROLLBACK TO sp1;

COMMIT;
```

What happens?

1. Rohit's balance decreases by ₹2,000.
2. Savepoint `sp1` is created.
3. Amit's balance increases by ₹2,000.
4. Savepoint `sp2` is created.
5. Priya's balance increases by ₹1,000.
6. `ROLLBACK TO sp1` cancels changes made after `sp1`.
7. `COMMIT` saves the remaining transaction changes.

Final result:

| Account Holder | Balance |
| -------------- | ------- |
| Rohit          | 13000   |
| Amit           | 20000   |
| Priya          | 30000   |

## **8. AUTOCOMMIT**

MySQL normally uses `AUTOCOMMIT = 1`.

It means each standalone SQL statement is automatically committed when it succeeds.

Check the setting:

```
SELECT @@autocommit;
```

Disable autocommit:

```
SET autocommit = 0;
```

Now execute:

```
UPDATE accounts
SET balance = balance + 1000
WHERE account_id = 104;
```

The change is not automatically committed.

Save it:

```
COMMIT;
```

Or cancel it:

```
ROLLBACK;
```

Enable autocommit again:

```
SET autocommit = 1;
```

## **9. Transaction with INSERT**

Transactions are not limited to UPDATE statements. They can also control INSERT operations.

```
START TRANSACTION;

INSERT INTO accounts VALUES
(105, 'Karan', 18000);

COMMIT;
```

Check:

```
SELECT * FROM accounts;
```

## **10. Transaction with DELETE**

```
START TRANSACTION;

DELETE FROM accounts
WHERE account_id = 105;

ROLLBACK;
```

The deleted record is restored because the deletion was not committed.

## **11. Important Transaction Commands**

| Command             | Description                            |
| ------------------- | -------------------------------------- |
| `START TRANSACTION` | Begins a transaction                   |
| `BEGIN`             | Alternative way to begin a transaction |
| `COMMIT`            | Saves changes                          |
| `ROLLBACK`          | Cancels uncommitted changes            |
| `SAVEPOINT`         | Creates a checkpoint                   |
| `ROLLBACK TO`       | Returns to a savepoint                 |
| `RELEASE SAVEPOINT` | Removes a savepoint                    |
| `SET AUTOCOMMIT`    | Controls automatic commits             |

**Important:** Transactions work as expected with transactional storage engines such as InnoDB. DDL commands such as `CREATE TABLE`, `ALTER TABLE` and `DROP TABLE` can cause implicit commits in MySQL, so do not treat them like ordinary transactional DML statements.

## **12. Practical Exercise**

Use the `bank_db` database.

**Question 1:** Transfer ₹2,000 from Priya to Neha using COMMIT.

**Question 2:** Transfer ₹5,000 from Amit to Rohit using ROLLBACK.

**Question 3:** Insert a new account for Sneha with ₹40,000 and commit it.

**Question 4:** Increase Neha's balance by ₹3,000, create a savepoint, then increase Priya's balance by ₹2,000. Roll back to the savepoint and commit.

**Question 5:** Delete Karan's account using a transaction and restore it using ROLLBACK.

## **13. Interview Questions**

1. What is a transaction in SQL?
2. What is the difference between COMMIT and ROLLBACK?
3. What is a SAVEPOINT?
4. What is AUTOCOMMIT in MySQL?
5. Can we use ROLLBACK after COMMIT?
6. What happens if a transaction fails?
7. Which MySQL storage engine supports transactions?
8. Can we use INSERT, UPDATE and DELETE inside a transaction?

## **Quick Revision**

## **Transaction Flow**

**START TRANSACTION**

**Execute SQL Statements**

**COMMIT**

Save changes

**ROLLBACK**

Cancel changes

**One-line definition for students:** A SQL transaction is a group of database operations that are executed as one unit, ensuring that changes are either saved together or cancelled together.
