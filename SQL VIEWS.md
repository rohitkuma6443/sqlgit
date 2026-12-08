# **SQL Views – Complete Tutorial with Database and Dataset**

A **View** in SQL is a virtual table created using a SQL query.

Instead of writing the same complex query repeatedly, we can save that query as a View and use it whenever required.

**Example:** Suppose a company wants to see employee details along with department names and salaries. Instead of writing a JOIN query every time, we can create a View called `employee_details`.

- Database: `company_db`
- Platform: MySQL 8.0+
- Dataset: Employees, Departments and Salaries

We will create the database first and then learn Views step by step.

# **1. Create Database**

```
CREATE DATABASE company_db;

USE company_db;
```

# **2. Create Tables**

We will use three tables.

| Table       | Purpose                 |
| ----------- | ----------------------- |
| employees   | Employee information    |
| departments | Department information  |
| salaries    | Employee salary details |

### **2.1 Departments Table**

```
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(50),
    location VARCHAR(50)
);
```

### **2.2 Employees Table**

```
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    gender VARCHAR(10),
    department_id INT,
    city VARCHAR(50),
    joining_date DATE,

    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);
```

### **2.3 Salaries Table**

```
CREATE TABLE salaries (
    salary_id INT PRIMARY KEY,
    employee_id INT,
    basic_salary DECIMAL(10,2),
    bonus DECIMAL(10,2),

    FOREIGN KEY (employee_id)
        REFERENCES employees(employee_id)
);
```

# **3. Insert Sample Data**

### **3.1 Insert Departments**

```
INSERT INTO departments VALUES
(1, 'IT', 'Mumbai'),
(2, 'HR', 'Pune'),
(3, 'Sales', 'Delhi'),
(4, 'Finance', 'Mumbai'),
(5, 'Marketing', 'Pune');
```

### **3.2 Insert Employees**

```
INSERT INTO employees VALUES
(101, 'Rohit', 'Male', 1, 'Mumbai', '2022-01-10'),
(102, 'Amit', 'Male', 2, 'Pune', '2021-03-15'),
(103, 'Priya', 'Female', 1, 'Mumbai', '2023-05-20'),
(104, 'Neha', 'Female', 3, 'Delhi', '2020-07-12'),
(105, 'Rahul', 'Male', 3, 'Pune', '2022-08-25'),
(106, 'Anjali', 'Female', 2, 'Mumbai', '2024-02-10'),
(107, 'Vikas', 'Male', 1, 'Delhi', '2019-11-05'),
(108, 'Sneha', 'Female', 5, 'Mumbai', '2023-09-18'),
(109, 'Karan', 'Male', 4, 'Pune', '2021-06-22'),
(110, 'Pooja', 'Female', 4, 'Delhi', '2022-12-01');
```

### **3.3 Insert Salaries**

```
INSERT INTO salaries VALUES
(1, 101, 55000, 5000),
(2, 102, 40000, 3000),
(3, 103, 65000, 6000),
(4, 104, 45000, 4000),
(5, 105, 48000, 3500),
(6, 106, 38000, 2000),
(7, 107, 75000, 8000),
(8, 108, 52000, 4500),
(9, 109, 70000, 7000),
(10, 110, 50000, 5000);
```

### **3.4 Verify Data**

```
SELECT * FROM employees;

SELECT * FROM departments;

SELECT * FROM salaries;
```

# **4. What is a View?**

Suppose we want to display employee information with department names.

Normally, we write:

```
SELECT
    e.employee_id,
    e.employee_name,
    e.city,
    d.department_name
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id;
```

Every time we need this information, we have to write the JOIN query again.

Instead, we can save this query as a View.

### **Create a View**

```
CREATE VIEW employee_details AS
SELECT
    e.employee_id,
    e.employee_name,
    e.gender,
    e.city,
    d.department_name,
    e.joining_date
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id;
```

### **Execute the View**

```
SELECT * FROM employee_details;
```

**Expected output:**

| employee_id | employee_name | gender | city   | department_name |
| ----------- | ------------- | ------ | ------ | --------------- |
| 101         | Rohit         | Male   | Mumbai | IT              |
| 102         | Amit          | Male   | Pune   | HR              |
| 103         | Priya         | Female | Mumbai | IT              |
| 104         | Neha          | Female | Delhi  | Sales           |
| 105         | Rahul         | Male   | Pune   | Sales           |
| 106         | Anjali        | Female | Mumbai | HR              |
| 107         | Vikas         | Male   | Delhi  | IT              |
| 108         | Sneha         | Female | Mumbai | Marketing       |
| 109         | Karan         | Male   | Pune   | Finance         |
| 110         | Pooja         | Female | Delhi  | Finance         |

**Important:** A normal View stores the query definition, not a separate copy of the result data. When you query the View, MySQL generally retrieves the current data from its underlying tables.

# **5. View with WHERE Condition**

We can create a View with a filtering condition.

### **Example: Mumbai Employees**

```
CREATE VIEW mumbai_employees AS
SELECT *
FROM employees
WHERE city = 'Mumbai';
```

Execute:

```
SELECT * FROM mumbai_employees;
```

Expected employees:

| employee_id | employee_name | city   |
| ----------- | ------------- | ------ |
| 101         | Rohit         | Mumbai |
| 103         | Priya         | Mumbai |
| 106         | Anjali        | Mumbai |
| 108         | Sneha         | Mumbai |

### **Example: Female Employees**

```
CREATE VIEW female_employees AS
SELECT *
FROM employees
WHERE gender = 'Female';
```

Execute:

```
SELECT * FROM female_employees;
```

### **Example: IT Department Employees**

```
CREATE VIEW it_employees AS
SELECT *
FROM employees
WHERE department_id = 1;
```

Execute:

```
SELECT * FROM it_employees;
```

# **6. View with JOIN**

A View can combine information from multiple tables.

### **Example: Employee Salary Details**

```
CREATE VIEW employee_salary_details AS
SELECT
    e.employee_id,
    e.employee_name,
    d.department_name,
    s.basic_salary,
    s.bonus,
    s.basic_salary + s.bonus AS total_salary
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id
JOIN salaries s
    ON e.employee_id = s.employee_id;
```

Execute:

```
SELECT * FROM employee_salary_details;
```

**Expected output:**

| Employee | Department | Basic Salary | Bonus | Total Salary |
| -------- | ---------- | ------------ | ----- | ------------ |
| Rohit    | IT         | 55,000       | 5,000 | 60,000       |
| Amit     | HR         | 40,000       | 3,000 | 43,000       |
| Priya    | IT         | 65,000       | 6,000 | 71,000       |
| Neha     | Sales      | 45,000       | 4,000 | 49,000       |
| Rahul    | Sales      | 48,000       | 3,500 | 51,500       |
| Anjali   | HR         | 38,000       | 2,000 | 40,000       |
| Vikas    | IT         | 75,000       | 8,000 | 83,000       |
| Sneha    | Marketing  | 52,000       | 4,500 | 56,500       |
| Karan    | Finance    | 70,000       | 7,000 | 77,000       |
| Pooja    | Finance    | 50,000       | 5,000 | 55,000       |

Now we can use this View directly:

```
SELECT *
FROM employee_salary_details
WHERE total_salary > 60000;
```

No need to write the JOIN again.

# **7. View with GROUP BY**

We can also save aggregate queries as Views.

### **Example: Department-wise Employee Count**

```
CREATE VIEW department_employee_count AS
SELECT
    d.department_name,
    COUNT(e.employee_id) AS total_employees
FROM departments d
LEFT JOIN employees e
    ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name;
```

Execute:

```
SELECT * FROM department_employee_count;
```

**Expected output:**

| Department | Total Employees |
| ---------- | --------------- |
| IT         | 3               |
| HR         | 2               |
| Sales      | 2               |
| Finance    | 2               |
| Marketing  | 1               |

### **Example: Department-wise Average Salary**

```
CREATE VIEW department_average_salary AS
SELECT
    d.department_name,
    AVG(s.basic_salary) AS average_salary
FROM departments d
JOIN employees e
    ON d.department_id = e.department_id
JOIN salaries s
    ON e.employee_id = s.employee_id
GROUP BY d.department_id, d.department_name;
```

Execute:

```
SELECT * FROM department_average_salary;
```

# **8. Filter Data from an Existing View**

Once a View is created, we can use it like a table in a SELECT query.

### **Example 1: Employees with salary above ₹50,000**

```
SELECT *
FROM employee_salary_details
WHERE basic_salary > 50000;
```

### **Example 2: Employees from IT department**

```
SELECT *
FROM employee_salary_details
WHERE department_name = 'IT';
```

### **Example 3: Sort employees by salary**

```
SELECT *
FROM employee_salary_details
ORDER BY total_salary DESC;
```

### **Example 4: Find the top 3 highest-paid employees**

```
SELECT *
FROM employee_salary_details
ORDER BY total_salary DESC
LIMIT 3;
```

**Output:**

| Employee | Total Salary |
| -------- | ------------ |
| Vikas    | 83,000       |
| Karan    | 77,000       |
| Priya    | 71,000       |

# **9. Update Data Through a View**

Some Views are updatable. This means we can update the underlying table through the View.

For example:

```
CREATE VIEW employee_basic_details AS
SELECT
    employee_id,
    employee_name,
    city
FROM employees;
```

Update through the View:

```
UPDATE employee_basic_details
SET city = 'Thane'
WHERE employee_id = 101;
```

Verify the original table:

```
SELECT *
FROM employees
WHERE employee_id = 101;
```

The employee's city will now be `Thane`.

**Important:** Not every View is updatable. Views involving `GROUP BY`, aggregate functions, `DISTINCT`, `UNION` and certain joins have restrictions. A simple single-table View is generally a good example of an updatable View.

# **10. WITH CHECK OPTION**

`WITH CHECK OPTION` prevents an update or insert through a View from creating a row that does not satisfy the View's WHERE condition.

### **Example**

```
CREATE VIEW pune_employees AS
SELECT *
FROM employees
WHERE city = 'Pune'
WITH CHECK OPTION;
```

Try:

```
UPDATE pune_employees
SET city = 'Delhi'
WHERE employee_id = 102;
```

**Result:** MySQL rejects this update because the employee would no longer satisfy the View condition `city = 'Pune'`.

But this is allowed:

```
UPDATE pune_employees
SET city = 'Pune'
WHERE employee_id = 102;
```

# **11. Create or Replace a View**

If you want to change an existing View definition, MySQL supports `CREATE OR REPLACE VIEW`.

Example:

```
CREATE OR REPLACE VIEW employee_details AS
SELECT
    e.employee_id,
    e.employee_name,
    e.city,
    d.department_name,
    e.joining_date
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id;
```

This replaces the previous definition of `employee_details`.

# **12. Rename and Delete Views**

### **Display all Views**

```
SHOW FULL TABLES
WHERE Table_type = 'VIEW';
```

### **View definition**

```
SHOW CREATE VIEW employee_details;
```

### **Delete a View**

```
DROP VIEW employee_details;
```

### **Delete only if it exists**

```
DROP VIEW IF EXISTS employee_details;
```

### **Rename a View**

MySQL does not provide a standard `RENAME VIEW` statement. Create a new View using the desired name, then drop the old one.

# **13. Types of Views**

| Type              | Description                                                                             |
| ----------------- | --------------------------------------------------------------------------------------- |
| Simple View       | Created using one table without grouping or aggregation                                 |
| Complex View      | Uses multiple tables, joins, grouping or aggregate functions                            |
| Updatable View    | Allows supported INSERT, UPDATE or DELETE operations through the View                   |
| Read-only View    | Cannot be modified through the View                                                     |
| Materialized View | Stores precomputed results physically; MySQL does not provide native materialized views |

**Note:** Simple and complex Views are common classifications based on their query structure. Updatable and read-only describe whether the View can be modified.

# **14. View vs Table**

| Feature          | Table                     | View                                           |
| ---------------- | ------------------------- | ---------------------------------------------- |
| Stores data      | Yes                       | Normally stores a query definition             |
| Physical storage | Stores rows               | Does not normally store result rows separately |
| Created using    | `CREATE TABLE`            | `CREATE VIEW`                                  |
| Updated          | Yes                       | Only if updatable                              |
| JOIN             | Can be queried using JOIN | Can contain JOIN                               |
| Data source      | Original records          | Underlying tables or Views                     |
| Main purpose     | Store data                | Simplify access to data                        |

# **15. View vs Stored Procedure**

| Feature             | View                            | Stored Procedure             |
| ------------------- | ------------------------------- | ---------------------------- |
| Created using       | `CREATE VIEW`                   | `CREATE PROCEDURE`           |
| Executed using      | `SELECT`                        | `CALL`                       |
| Parameters          | No procedure-style parameters   | Supports IN, OUT, INOUT      |
| Stores              | Query definition                | SQL statements               |
| Main purpose        | Present data as a virtual table | Execute reusable SQL logic   |
| INSERT/UPDATE       | Possible for eligible Views     | Can execute these operations |
| Multiple statements | No procedure body               | Yes                          |

# **16. Real-World Applications of Views**

| Business requirement           | View name                   |
| ------------------------------ | --------------------------- |
| Display employee details       | `employee_details`          |
| Display employee salaries      | `employee_salary_details`   |
| Show Mumbai employees          | `mumbai_employees`          |
| Show department employee count | `department_employee_count` |
| Show average department salary | `department_average_salary` |
| Show female employees          | `female_employees`          |

Views can also be used to restrict access to selected columns. For example, an employee-facing View might expose employee names and departments without exposing salary information. However, you must configure database permissions correctly; simply creating a View does not automatically secure the underlying tables.

# **17. Practice Questions**

Use the same `company_db` database.

| No. | Level    | Practical question                                                              |
| --- | -------- | ------------------------------------------------------------------------------- |
| 1   | Easy     | Create a View to display all employees.                                         |
| 2   | Easy     | Create a View to display female employees.                                      |
| 3   | Easy     | Create a View to display employees from Mumbai.                                 |
| 4   | Easy     | Create a View to display employees from the IT department.                      |
| 5   | Easy     | Create a View to display employees who joined after 2022.                       |
| 6   | Medium   | Create a View to display employee details with department names.                |
| 7   | Medium   | Create a View to display employee salary details.                               |
| 8   | Medium   | Create a View to calculate total salary including bonus.                        |
| 9   | Medium   | Create a View to calculate department-wise employee count.                      |
| 10  | Medium   | Create a View to calculate department-wise average salary.                      |
| 11  | Medium   | Create a View to display employees earning above ₹50,000.                       |
| 12  | Medium   | Create a View to display employees from Pune with their department names.       |
| 13  | Advanced | Create a View to display the highest-paid employee in each department.          |
| 14  | Advanced | Create a View to display department-wise minimum and maximum salary.            |
| 15  | Advanced | Create a View to display employees with more than five years of service.        |
| 16  | Advanced | Create a View that hides salary information and displays only employee details. |

# **18. Interview Questions**

1. What is a View in SQL?
2. Why do we use Views?
3. Is a View a physical table?
4. Does a View store data?
5. What is the difference between a View and a Table?
6. Can we create a View using multiple tables?
7. Can we update data through a View?
8. What is a complex View?
9. What is `WITH CHECK OPTION`?
10. How do you delete a View?
11. Can we create a View using another View?
12. What is the difference between a View and a Stored Procedure?
13. Does MySQL support materialized Views natively?
14. Can Views be used to restrict access to sensitive columns?

## **19. Quick Revision**

| SQL command              | Purpose                                  |
| ------------------------ | ---------------------------------------- |
| `CREATE VIEW`            | Create a View                            |
| `CREATE OR REPLACE VIEW` | Replace an existing View definition      |
| `SELECT`                 | Retrieve View data                       |
| `UPDATE`                 | Update data through an updatable View    |
| `WITH CHECK OPTION`      | Enforce View conditions on modifications |
| `SHOW CREATE VIEW`       | Display View definition                  |
| `DROP VIEW`              | Delete a View                            |

**Remember:** A View is a saved SQL query that behaves like a virtual table. It simplifies complex queries, improves code reusability and can provide controlled access to selected data.

Next, I can teach **SQL Triggers with a complete database and dataset**, using the same `company_db` tables.
