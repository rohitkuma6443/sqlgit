# **MySQL Transactions **

## **1. What is a Transaction in MySQL?**

A **Transaction** is a group of SQL operations that are executed as a single unit.

Either:

- All operations are successfully completed.
- Or none of the operations are saved.

**Real-world example: Bank Money Transfer**

Suppose Rohit wants to transfer ₹5,000 to Priya.

Two operations are required:

1. Deduct ₹5,000 from Rohit's account.
2. Add ₹5,000 to Priya's account.

What happens if money is deducted from Rohit but not added to Priya?

This is where SQL Transactions are useful.

A transaction ensures that both operations succeed or both are cancelled.

## **2. Create a Database**

Let's create a database and use a common dataset throughout this tutorial.

```
CREATE DATABASE BankDB;

USE BankDB;
```

### **Create Accounts Table**

```
CREATE TABLE Accounts (
    AccountID INT PRIMARY KEY,
    AccountHolder VARCHAR(50),
    Balance DECIMAL(10,2)
);
```

### **Insert Sample Data**

```
INSERT INTO Accounts VALUES
(101, 'Rohit', 20000),
(102, 'Priya', 15000),
(103, 'Amit', 10000);
```

### **View Records**

```
SELECT * FROM Accounts;
```

**Output:**

| AccountID | AccountHolder | Balance |
| --------- | ------------- | ------- |
| 101       | Rohit         | 20000   |
| 102       | Priya         | 15000   |
| 103       | Amit          | 10000   |

## **3. Important Transaction Commands**

MySQL provides four important transaction commands.

| Command           | Purpose                        |
| ----------------- | ------------------------------ |
| START TRANSACTION | Starts a transaction           |
| COMMIT            | Permanently saves changes      |
| ROLLBACK          | Cancels uncommitted changes    |
| SAVEPOINT         | Creates a temporary checkpoint |

Let's understand each command practically.

## **4. START TRANSACTION**

`START TRANSACTION` begins a new transaction.

Example:

```
START TRANSACTION;

UPDATE Accounts
SET Balance = Balance - 5000
WHERE AccountID = 101;

SELECT * FROM Accounts;
```

Rohit's balance will become ₹15,000 inside the current transaction.

However, the change is not permanently saved yet.

## **5. COMMIT**

`COMMIT` permanently saves all changes made during the current transaction.

Example:

```
START TRANSACTION;

UPDATE Accounts
SET Balance = Balance - 5000
WHERE AccountID = 101;

UPDATE Accounts
SET Balance = Balance + 5000
WHERE AccountID = 102;

COMMIT;
```

Check the records:

```
SELECT * FROM Accounts;
```

**Output:**

| AccountHolder | Balance |
| ------------- | ------- |
| Rohit         | 15000   |
| Priya         | 20000   |
| Amit          | 10000   |

Both operations have been permanently saved.

Transaction committed

## **6. ROLLBACK**

`ROLLBACK` cancels all changes made after the transaction started, provided they have not been committed.

Example:

```
START TRANSACTION;

UPDATE Accounts
SET Balance = Balance - 3000
WHERE AccountID = 101;

ROLLBACK;
```

Check the records:

```
SELECT * FROM Accounts;
```

Rohit's balance will remain unchanged at ₹15,000.

Changes cancelled

**Important:** Once you execute `COMMIT`, you cannot use `ROLLBACK` to undo those changes.

## **7. SAVEPOINT**

A `SAVEPOINT` creates a checkpoint inside a transaction.

It allows you to roll back to a specific point instead of cancelling the entire transaction.

Example:

```
START TRANSACTION;

-- First operation
UPDATE Accounts
SET Balance = Balance - 1000
WHERE AccountID = 101;

-- Create checkpoint
SAVEPOINT sp1;

-- Second operation
UPDATE Accounts
SET Balance = Balance - 2000
WHERE AccountID = 102;

-- Create another checkpoint
SAVEPOINT sp2;

-- Third operation
UPDATE Accounts
SET Balance = Balance + 3000
WHERE AccountID = 103;
```

Now suppose you want to cancel only the third operation.

```
ROLLBACK TO SAVEPOINT sp2;
```

Then save the remaining changes:

```
COMMIT;
```

**Result:**

- Rohit: ₹1,000 deducted.
- Priya: ₹2,000 deducted.
- Amit: No change.

Only the third operation was cancelled.

## **8. ACID Properties of Transactions**

Every reliable database transaction should follow four important properties called ACID.

**A – Atomicity**

All operations happen successfully, or none happen.

Example: Money should not be deducted without being credited.

**C – Consistency**

The database must remain valid before and after a transaction.

Example: Account balance should not violate the business rules.

**I – Isolation**

Multiple transactions should not interfere with each other incorrectly.

Example: Two users transferring money simultaneously should not create incorrect balances.

**D – Durability**

Once committed, changes remain saved even after a system restart.

## **9. Important MySQL Transaction Rules**

1. Transactions work with transactional storage engines such as **InnoDB**.
2. `COMMIT` permanently saves changes.
3. `ROLLBACK` cancels uncommitted changes.
4. `SAVEPOINT` allows partial rollback.
5. DDL statements such as `CREATE`, `ALTER`, and `DROP` generally cause implicit commits in MySQL.
6. `ROLLBACK` cannot undo changes that have already been committed.

Check your table engine:

```
SHOW TABLE STATUS
WHERE Name = 'Accounts';
```

If required, use:

```
ALTER TABLE Accounts ENGINE = InnoDB;
```

## **10. Complete Practical Example: Bank Transfer**

Let's combine everything into one transaction.

```
START TRANSACTION;

-- Step 1: Deduct money from Rohit
UPDATE Accounts
SET Balance = Balance - 5000
WHERE AccountID = 101
AND Balance >= 5000;

-- Step 2: Add money to Priya
UPDATE Accounts
SET Balance = Balance + 5000
WHERE AccountID = 102;

-- Step 3: Save changes
COMMIT;
```

**Important:** This simple example assumes both accounts exist and the debit succeeds. In a real banking application, check that exactly one row was updated in each operation. If any check fails, execute `ROLLBACK` instead of `COMMIT`.

## **11. Difference Between COMMIT, ROLLBACK and SAVEPOINT**

| Feature          | COMMIT       | ROLLBACK       | SAVEPOINT         |
| ---------------- | ------------ | -------------- | ----------------- |
| Purpose          | Save changes | Cancel changes | Create checkpoint |
| Permanent        | Yes          | No             | No                |
| Partial rollback | No           | No             | Yes               |
| Transaction      | Ends         | Ends           | Continues         |

## **12. Student Practice Questions**

Use the same `BankDB` database and `Accounts` table.

**Q1. Basic**

Start a transaction and deduct ₹2,000 from Amit's account. Cancel the transaction using ROLLBACK.

**Q2. Basic**

Add ₹3,000 to Priya's account and permanently save the changes using COMMIT.

**Q3. Intermediate**

Transfer ₹4,000 from Rohit to Amit using a single transaction.

**Q4. Intermediate**

Deduct ₹1,000 from Rohit, create a SAVEPOINT, deduct ₹2,000 from Priya, and roll back only the second operation.

**Q5. Intermediate**

Explain what will happen:

```
START TRANSACTION;

UPDATE Accounts
SET Balance = Balance + 5000
WHERE AccountID = 101;

COMMIT;

ROLLBACK;
```

**Q6. Practical**

Write a transaction that transfers ₹3,000 from Priya to Amit. If Priya has insufficient balance, the transfer should be cancelled.

## **13. Quick Revision**

- Transaction = Group of SQL operations treated as one unit.
- START TRANSACTION = Start transaction.
- COMMIT = Save changes permanently.
- ROLLBACK = Cancel uncommitted changes.
- SAVEPOINT = Create a checkpoint.
- ACID = Atomicity, Consistency, Isolation, Durability.
- InnoDB = MySQL transactional storage engine.

**Next topic in Database Architecture:** Indexes in MySQL.
