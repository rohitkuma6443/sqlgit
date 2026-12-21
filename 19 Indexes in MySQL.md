# **SQL Indexes in MySQL**

An **Index** is a database object that improves the speed of data retrieval from a table.

Think about a book:

- Without an index: You may need to check every page.
- With an index: You can directly find the page number.

SQL indexes work similarly.

## **1. Create Database and Dataset**

```
CREATE DATABASE company_db;

USE company_db;

CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    EmpName VARCHAR(50),
    Department VARCHAR(50),
    City VARCHAR(50),
    Salary DECIMAL(10,2)
);
```

Insert sample records:

```
INSERT INTO Employees VALUES
(1, 'Rohit', 'IT', 'Mumbai', 45000),
(2, 'Amit', 'HR', 'Delhi', 35000),
(3, 'Priya', 'IT', 'Pune', 55000),
(4, 'Neha', 'Sales', 'Mumbai', 40000),
(5, 'Rahul', 'HR', 'Delhi', 30000),
(6, 'Sneha', 'IT', 'Mumbai', 60000),
(7, 'Karan', 'Sales', 'Pune', 42000),
(8, 'Pooja', 'HR', 'Mumbai', 38000),
(9, 'Vikas', 'IT', 'Delhi', 52000),
(10, 'Anjali', 'Sales', 'Pune', 48000);
```

## **2. How SQL Works Without an Index**

```
SELECT *
FROM Employees
WHERE EmpName = 'Sneha';
```

Without an index on `EmpName`, MySQL may perform a Full Table Scan, checking records one by one.

## **3. Create an Index**

```
CREATE INDEX idx_empname
ON Employees(EmpName);
```

Now execute:

```
SELECT *
FROM Employees
WHERE EmpName = 'Sneha';
```

MySQL can use the index to find the matching record more efficiently.

## **4. Types of Indexes in MySQL**

### **4.1 Primary Key Index**

A Primary Key automatically creates an index.

```
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    StudentName VARCHAR(50),
    City VARCHAR(50)
);
```

Features:

- Does not allow duplicate values.
- Does not allow NULL values.
- InnoDB uses a clustered index for the Primary Key.

### **4.2 Unique Index**

Prevents duplicate values in a column.

```
ALTER TABLE Employees
ADD Email VARCHAR(100);

CREATE UNIQUE INDEX idx_email
ON Employees(Email);
```

Useful for email addresses, usernames and registration numbers.

### **4.3 Single Column Index**

An index created on one column.

```
CREATE INDEX idx_city
ON Employees(City);
```

Example:

```
SELECT *
FROM Employees
WHERE City = 'Mumbai';
```

### **4.4 Composite Index (Multiple Column Index)**

An index created on two or more columns.

```
CREATE INDEX idx_dept_city
ON Employees(Department, City);
```

Example:

```
SELECT *
FROM Employees
WHERE Department = 'IT'
AND City = 'Mumbai';
```

**Leftmost Prefix Rule**

For the index `(Department, City)`:

| Query             | Index usability |
| ----------------- | --------------- |
| Department        | Yes             |
| Department + City | Yes             |
| City only         | Generally no    |

The order of columns matters in a composite index.

### **4.5 Full-Text Index**

Used to search words inside large text columns.

```
CREATE TABLE Articles (
    ArticleID INT PRIMARY KEY,
    Title VARCHAR(200),
    Content TEXT
);
```

Create index:

```
CREATE FULLTEXT INDEX idx_content
ON Articles(Content);
```

Search:

```
SELECT *
FROM Articles
WHERE MATCH(Content)
AGAINST('Python');
```

## **5. Check Existing Indexes**

```
SHOW INDEX FROM Employees;
```

This displays index names, indexed columns, uniqueness and other index information.

## **6. Delete an Index**

```
DROP INDEX idx_empname
ON Employees;
```

This deletes the index, not the table records.

## **7. EXPLAIN Command**

The `EXPLAIN` command helps us understand how MySQL executes a query.

```
EXPLAIN
SELECT *
FROM Employees
WHERE EmpName = 'Sneha';
```

Important columns:

| Column        | Meaning                          |
| ------------- | -------------------------------- |
| type          | Access method                    |
| possible_keys | Indexes MySQL could use          |
| key           | Index actually selected          |
| rows          | Estimated rows examined          |
| Extra         | Additional execution information |

## **8. Advantages and Disadvantages**

**Advantages**

- Faster data retrieval.
- Improves WHERE clause performance.
- Helps JOIN operations.
- Can improve ORDER BY and GROUP BY operations.

**Disadvantages**

- Requires additional storage.
- Can slow down INSERT operations.
- Can slow down UPDATE operations.
- Can slow down DELETE operations.
- Too many indexes increase maintenance costs.

## **9. Practical Examples**

Consider an e-commerce Products table:

```
CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(100),
    Category VARCHAR(50),
    Price DECIMAL(10,2)
);
```

**Example 1: Search by Product Name**

```
CREATE INDEX idx_product_name
ON Products(ProductName);

SELECT *
FROM Products
WHERE ProductName = 'Laptop';
```

**Example 2: Search by Category**

```
CREATE INDEX idx_category
ON Products(Category);

SELECT *
FROM Products
WHERE Category = 'Electronics';
```

**Example 3: Search by Category and Price**

```
CREATE INDEX idx_category_price
ON Products(Category, Price);

SELECT *
FROM Products
WHERE Category = 'Electronics'
AND Price > 30000;
```

## **10. Summary**

| Index Type          | Purpose                     |
| ------------------- | --------------------------- |
| Primary Key Index   | Uniquely identifies records |
| Unique Index        | Prevents duplicate values   |
| Single Column Index | Indexes one column          |
| Composite Index     | Indexes multiple columns    |
| Full-Text Index     | Searches text content       |

**Important:** Indexes improve read performance but require additional storage and maintenance during data modifications.
