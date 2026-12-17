# **MySQL Indexes – Composite Index, Full-Text Index, SHOW INDEX, DROP INDEX & EXPLAIN**

We will learn these concepts using one common database with practical examples.

## **1. Create Database and Dataset**

First, create a database.

```
CREATE DATABASE IndexDemo;

USE IndexDemo;
```

Create an Employees table:

```
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    EmpName VARCHAR(100),
    Department VARCHAR(50),
    City VARCHAR(50),
    Salary DECIMAL(10,2)
);
```

Insert sample records:

```
INSERT INTO Employees VALUES
(1, 'Rahul Sharma', 'IT', 'Mumbai', 45000),
(2, 'Priya Verma', 'HR', 'Delhi', 35000),
(3, 'Amit Patel', 'IT', 'Mumbai', 55000),
(4, 'Sneha Singh', 'Finance', 'Pune', 40000),
(5, 'Vikas Gupta', 'IT', 'Delhi', 60000),
(6, 'Neha Joshi', 'HR', 'Mumbai', 38000),
(7, 'Karan Mehta', 'Finance', 'Mumbai', 42000),
(8, 'Pooja Shah', 'IT', 'Pune', 50000),
(9, 'Rohit Kumar', 'Sales', 'Delhi', 30000),
(10, 'Anjali Rao', 'Sales', 'Mumbai', 32000);
```

Check the dataset:

```
SELECT * FROM Employees;
```

## **2. Composite Index (Multiple Column Index)**

**Definition:**

A Composite Index is an index created on two or more columns of a table.

It helps MySQL search records efficiently when queries use multiple columns together.

### **Example: Create Composite Index**

Suppose we frequently search employees using their Department and City.

```
CREATE INDEX idx_dept_city
ON Employees(Department, City);
```

Here:

- `idx_dept_city` = Index name.
- `Department` = First indexed column.
- `City` = Second indexed column.

### **Example 1: Search using Department**

```
SELECT *
FROM Employees
WHERE Department = 'IT';
```

Index can be used

Because Department is the first column in our composite index.

### **Example 2: Search using Department and City**

```
SELECT *
FROM Employees
WHERE Department = 'IT'
AND City = 'Mumbai';
```

Index can be used

MySQL can use both columns of the composite index.

### **Example 3: Search using City only**

```
SELECT *
FROM Employees
WHERE City = 'Mumbai';
```

Generally not usable efficiently

Why?

Because City is the second column in our composite index, and the first column (Department) is missing.

### **Leftmost Prefix Rule**

For this index:

```
CREATE INDEX idx_dept_city
ON Employees(Department, City);
```

| Query condition     | Index usability     |
| ------------------- | ------------------- |
| Department          | Yes                 |
| Department + City   | Yes                 |
| City only           | Generally no        |
| Department + Salary | Yes, for Department |
| City + Salary       | Generally no        |

**Important:** The order of columns matters when creating a composite index.

## **3. Full-Text Index**

**Definition:**

A Full-Text Index is used to search specific words or phrases inside large text columns.

It is useful for:

- Article searching
- Blog searching
- Product descriptions
- News websites
- Document content searching

### **Step 1: Create Articles Table**

```
CREATE TABLE Articles (
    ArticleID INT PRIMARY KEY,
    Title VARCHAR(200),
    Content TEXT
);
```

### **Step 2: Insert Dataset**

```
INSERT INTO Articles VALUES
(1, 'Learn Python',
 'Python is a popular programming language used in data analytics.'),

(2, 'Learn SQL',
 'SQL is used to manage and retrieve data from databases.'),

(3, 'Power BI Tutorial',
 'Power BI is used for business intelligence and data visualization.'),

(4, 'Python for Data Science',
 'Python is widely used in machine learning and data science.'),

(5, 'MySQL Database',
 'MySQL is a relational database management system.');
```

Check records:

```
SELECT * FROM Articles;
```

### **Step 3: Create Full-Text Index**

```
CREATE FULLTEXT INDEX idx_content
ON Articles(Content);
```

This creates a Full-Text Index on the Content column.

### **Step 4: Search for a Word**

```
SELECT *
FROM Articles
WHERE MATCH(Content)
AGAINST('Python');
```

**Expected result:**

| ArticleID | Title                   |
| --------- | ----------------------- |
| 1         | Learn Python            |
| 4         | Python for Data Science |

MySQL searches for the word Python in the Content column.

### **Step 5: Search in Multiple Columns**

You can also create a Full-Text Index on Title and Content.

```
CREATE FULLTEXT INDEX idx_title_content
ON Articles(Title, Content);
```

Search:

```
SELECT *
FROM Articles
WHERE MATCH(Title, Content)
AGAINST('Python');
```

**Note:** InnoDB supports FULLTEXT indexes. Very common words, stopwords, and minimum token length settings can affect search results.

## **4. Check Existing Indexes – SHOW INDEX**

**Definition:**

`SHOW INDEX` displays all indexes created on a particular table.

### **Syntax**

```
SHOW INDEX FROM TableName;
```

### **Example**

```
SHOW INDEX FROM Employees;
```

You will see information such as:

| Column       | Meaning                    |
| ------------ | -------------------------- |
| Table        | Table name                 |
| Non_unique   | 0 = Unique, 1 = Non-unique |
| Key_name     | Index name                 |
| Seq_in_index | Column position in index   |
| Column_name  | Indexed column             |
| Index_type   | Index type, such as BTREE  |

**Example:**

If you created:

```
CREATE INDEX idx_dept_city
ON Employees(Department, City);
```

You will find two entries:

| Key_name      | Seq_in_index | Column_name |
| ------------- | ------------ | ----------- |
| idx_dept_city | 1            | Department  |
| idx_dept_city | 2            | City        |

This helps you understand which columns belong to an index and their order.

## **5. Delete an Index – DROP INDEX**

**Definition:**

`DROP INDEX` removes an existing index from a table.

It does not delete the table or its records.

### **Syntax**

```
DROP INDEX index_name
ON table_name;
```

### **Example**

First, create an index:

```
CREATE INDEX idx_empname
ON Employees(EmpName);
```

Check the index:

```
SHOW INDEX FROM Employees;
```

Delete the index:

```
DROP INDEX idx_empname
ON Employees;
```

Check again:

```
SHOW INDEX FROM Employees;
```

The index `idx_empname` will no longer exist.

**Remember:**

- `DROP INDEX` removes an index.
- `DROP TABLE` removes a complete table.
- `DELETE` removes table records.

## **6. EXPLAIN Command**

**Definition:**

`EXPLAIN` helps us understand how MySQL executes a SQL query.

It shows whether MySQL uses an index or performs a table scan.

It is useful for query performance optimization.

### **Step 1: Create an Index**

```
CREATE INDEX idx_empname
ON Employees(EmpName);
```

### **Step 2: Execute EXPLAIN**

```
EXPLAIN
SELECT *
FROM Employees
WHERE EmpName = 'Sneha Singh';
```

### **Step 3: Understand the Output**

Important columns in EXPLAIN:

| Column        | Meaning                           |
| ------------- | --------------------------------- |
| id            | Query execution identifier        |
| select_type   | Type of SELECT query              |
| table         | Table being accessed              |
| type          | How MySQL accesses the table      |
| possible_keys | Indexes that could be used        |
| key           | Index actually selected           |
| rows          | Estimated number of rows examined |
| Extra         | Additional execution information  |

### **Important: Understanding the&#x20;**`type`**&#x20;Column**

| Type   | Meaning                                       |
| ------ | --------------------------------------------- |
| system | Table has one row                             |
| const  | At most one matching row using a unique index |
| eq_ref | One matching row per preceding table row      |
| ref    | Index lookup for matching values              |
| range  | Index range scan                              |
| index  | Full index scan                               |
| ALL    | Full table scan                               |

Generally, `const`, `eq_ref`, and `ref` are efficient access types. `ALL` often indicates that MySQL scans the entire table.

### **Example: Without Index**

First, remove the index:

```
DROP INDEX idx_empname
ON Employees;
```

Now execute:

```
EXPLAIN
SELECT *
FROM Employees
WHERE EmpName = 'Sneha Singh';
```

You may see:

| Column        | Expected observation |
| ------------- | -------------------- |
| type          | ALL                  |
| possible_keys | NULL                 |
| key           | NULL                 |
| rows          | Estimated table rows |

MySQL may scan the entire table.

### **Example: With Index**

Create the index again:

```
CREATE INDEX idx_empname
ON Employees(EmpName);
```

Execute:

```
EXPLAIN
SELECT *
FROM Employees
WHERE EmpName = 'Sneha Singh';
```

You may see:

| Column        | Expected observation    |
| ------------- | ----------------------- |
| type          | ref                     |
| possible_keys | idx_empname             |
| key           | idx_empname             |
| rows          | Estimated matching rows |

Now MySQL can use the index to find the employee.

**Important:** These are illustrative observations, not guaranteed output. Our dataset has only 10 records, so MySQL's optimizer may choose a table scan even when an index exists. Index selection depends on table size, data distribution, statistics and query conditions.

## **7. Complete Practical Summary**

| Concept         | SQL Command           | Purpose                 |
| --------------- | --------------------- | ----------------------- |
| Composite Index | CREATE INDEX          | Index multiple columns  |
| Full-Text Index | CREATE FULLTEXT INDEX | Search words in text    |
| Show Index      | SHOW INDEX            | View existing indexes   |
| Drop Index      | DROP INDEX            | Delete an index         |
| Explain         | EXPLAIN               | Analyze query execution |

## **8. Important Practical Rules**

1. Indexes improve data retrieval in suitable queries.
2. Indexes can slow down INSERT, UPDATE and DELETE operations because indexes also need maintenance.
3. Avoid creating unnecessary indexes.
4. Composite index column order matters.
5. Use EXPLAIN to analyze query execution.
6. Primary keys automatically create a unique index in MySQL.
7. Full-Text Index is different from a normal B-tree index.

## **9. Practical SQL Assignment**

Use the `IndexDemo` database and perform these tasks.

1. Create a composite index on `Department` and `City`.
2. Write a query to find all IT employees.
3. Write a query to find IT employees working in Mumbai.
4. Write a query to find employees working in Mumbai using City only.
5. Create an index on Salary.
6. Display all indexes of Employees.
7. Delete the Salary index.
8. Create a Full-Text Index on Articles Content.
9. Search articles containing the word `Database`.
10. Use EXPLAIN to analyze a query that searches employees by EmpName.

**Learning objective:** Understand how MySQL indexes work, when they are useful, and how to analyze their usage through EXPLAIN.
