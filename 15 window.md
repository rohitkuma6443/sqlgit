# **SQL Window Functions – Complete Tutorial with Dataset**

## **1. What is a Window Function?**

A **Window Function** performs calculations across a group of related rows without combining those rows into a single result row.

It allows us to calculate:

- Row numbers
- Rankings
- Running totals
- Moving averages
- Previous and next row values
- Department-wise rankings
- Percentage contribution
- First and last values

### **Understand the difference: GROUP BY vs Window Function**

Suppose we have the following employee data.

| Employee | Department | Salary |
| -------- | ---------- | ------ |
| Rohit    | IT         | 55000  |
| Priya    | IT         | 65000  |
| Vikas    | IT         | 75000  |
| Amit     | Sales      | 35000  |
| Rahul    | Sales      | 48000  |

**Using GROUP BY:**

```
SELECT department,
       AVG(salary) AS avg_salary
FROM employees
GROUP BY department;
```

Output:

| Department | avg_salary |
| ---------- | ---------- |
| IT         | 65000      |
| Sales      | 41500      |

Notice that we get only two rows.

**Using Window Function:**

```
SELECT employee_name,
       department,
       salary,
       AVG(salary) OVER (
           PARTITION BY department
       ) AS department_avg
FROM employees;
```

Output:

| Employee | Department | Salary | department_avg |
| -------- | ---------- | ------ | -------------- |
| Rohit    | IT         | 55000  | 65000          |
| Priya    | IT         | 65000  | 65000          |
| Vikas    | IT         | 75000  | 65000          |
| Amit     | Sales      | 35000  | 41500          |
| Rahul    | Sales      | 48000  | 41500          |

**Key difference:** GROUP BY combines rows, whereas a window function calculates over related rows and retains individual records.

# **2. Create Database and Dataset**

We will create two tables:

1. `employees`
2. `sales`

## **2.1 Create Database**

```
CREATE DATABASE window_function_db;

USE window_function_db;
```

## **2.2 Employees Table**

```
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50),
    department VARCHAR(50),
    salary DECIMAL(10,2),
    city VARCHAR(50)
);

INSERT INTO employees VALUES
(101, 'Rohit', 'IT', 55000, 'Mumbai'),
(102, 'Amit', 'Sales', 35000, 'Pune'),
(103, 'Priya', 'IT', 65000, 'Mumbai'),
(104, 'Neha', 'HR', 42000, 'Delhi'),
(105, 'Rahul', 'Sales', 48000, 'Pune'),
(106, 'Anjali', 'HR', 40000, 'Mumbai'),
(107, 'Vikas', 'IT', 75000, 'Delhi'),
(108, 'Sneha', 'Marketing', 52000, 'Mumbai'),
(109, 'Karan', 'Finance', 70000, 'Pune'),
(110, 'Pooja', 'Finance', 50000, 'Delhi'),
(111, 'Arjun', 'Sales', 45000, 'Nashik'),
(112, 'Meera', 'Marketing', 58000, 'Pune'),
(113, 'Suresh', 'IT', 62000, 'Thane'),
(114, 'Kavita', 'HR', 44000, 'Mumbai'),
(115, 'Nikhil', 'Finance', 68000, 'Delhi');
```

### **Employees Dataset**

| employee_id | employee_name | department | salary | city   |
| ----------- | ------------- | ---------- | ------ | ------ |
| 101         | Rohit         | IT         | 55000  | Mumbai |
| 102         | Amit          | Sales      | 35000  | Pune   |
| 103         | Priya         | IT         | 65000  | Mumbai |
| 104         | Neha          | HR         | 42000  | Delhi  |
| 105         | Rahul         | Sales      | 48000  | Pune   |
| 106         | Anjali        | HR         | 40000  | Mumbai |
| 107         | Vikas         | IT         | 75000  | Delhi  |
| 108         | Sneha         | Marketing  | 52000  | Mumbai |
| 109         | Karan         | Finance    | 70000  | Pune   |
| 110         | Pooja         | Finance    | 50000  | Delhi  |
| 111         | Arjun         | Sales      | 45000  | Nashik |
| 112         | Meera         | Marketing  | 58000  | Pune   |
| 113         | Suresh        | IT         | 62000  | Thane  |
| 114         | Kavita        | HR         | 44000  | Mumbai |
| 115         | Nikhil        | Finance    | 68000  | Delhi  |

## **2.3 Sales Table**

```
CREATE TABLE sales (
    sale_id INT PRIMARY KEY,
    employee_id INT,
    sales_amount DECIMAL(10,2),
    sale_date DATE,
    FOREIGN KEY (employee_id)
        REFERENCES employees(employee_id)
);

INSERT INTO sales VALUES
(1001, 101, 75000, '2026-01-05'),
(1002, 102, 35000, '2026-01-07'),
(1003, 103, 90000, '2026-01-10'),
(1004, 104, 50000, '2026-01-12'),
(1005, 105, 60000, '2026-01-15'),
(1006, 106, 40000, '2026-01-18'),
(1007, 107, 95000, '2026-01-20'),
(1008, 108, 52000, '2026-01-23'),
(1009, 101, 45000, '2026-01-25'),
(1010, 102, 55000, '2026-01-28'),
(1011, 103, 70000, '2026-02-02'),
(1012, 104, 36000, '2026-02-05'),
(1013, 105, 65000, '2026-02-08'),
(1014, 106, 25000, '2026-02-11'),
(1015, 107, 85000, '2026-02-15'),
(1016, 108, 30000, '2026-02-18'),
(1017, 109, 75000, '2026-02-20'),
(1018, 110, 22000, '2026-02-23'),
(1019, 101, 36000, '2026-02-25'),
(1020, 103, 25000, '2026-02-28'),
(1021, 111, 15000, '2026-03-02'),
(1022, 112, 18000, '2026-03-04'),
(1023, 113, 150000, '2026-03-06'),
(1024, 114, 12000, '2026-03-08'),
(1025, 115, 45000, '2026-03-10'),
(1026, 101, 10000, '2026-03-12'),
(1027, 102, 12000, '2026-03-15'),
(1028, 103, 44000, '2026-03-18'),
(1029, 104, 6000, '2026-03-20'),
(1030, 105, 5000, '2026-03-22');
```

Verify:

```
SELECT * FROM employees;
SELECT * FROM sales;
```

# **3. Window Function Syntax**

```
SELECT
    column_name,

    WINDOW_FUNCTION() OVER (
        PARTITION BY column_name
        ORDER BY column_name
        ROWS BETWEEN ...
    ) AS result

FROM table_name;
```

Understand each part:

| Component       | Meaning                                           |
| --------------- | ------------------------------------------------- |
| Window Function | The calculation to perform                        |
| OVER()          | Defines the window                                |
| PARTITION BY    | Divides rows into groups                          |
| ORDER BY        | Defines the order of rows                         |
| ROWS BETWEEN    | Defines the exact frame of rows to calculate over |

You do not need to use all these clauses in every window function.

# **4. ROW_NUMBER()**

`ROW_NUMBER()` assigns a unique sequential number to each row.

## **Example 1: Give serial numbers to employees**

```
SELECT
    employee_id,
    employee_name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC
    ) AS row_num
FROM employees;
```

Expected output:

| employee_name | salary | row_num |
| ------------- | ------ | ------- |
| Vikas         | 75000  | 1       |
| Karan         | 70000  | 2       |
| Nikhil        | 68000  | 3       |
| Priya         | 65000  | 4       |
| Suresh        | 62000  | 5       |
| Meera         | 58000  | 6       |
| Rohit         | 55000  | 7       |
| Sneha         | 52000  | 8       |
| Pooja         | 50000  | 9       |
| Rahul         | 48000  | 10      |
| Arjun         | 45000  | 11      |
| Kavita        | 44000  | 12      |
| Neha          | 42000  | 13      |
| Anjali        | 40000  | 14      |
| Amit          | 35000  | 15      |

## **Example 2: Department-wise row numbering**

```
SELECT
    employee_name,
    department,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department
        ORDER BY salary DESC
    ) AS row_num
FROM employees;
```

Expected output:

| employee_name | department | salary | row_num |
| ------------- | ---------- | ------ | ------- |
| Vikas         | IT         | 75000  | 1       |
| Priya         | IT         | 65000  | 2       |
| Suresh        | IT         | 62000  | 3       |
| Rohit         | IT         | 55000  | 4       |
| Karan         | Finance    | 70000  | 1       |
| Nikhil        | Finance    | 68000  | 2       |
| Pooja         | Finance    | 50000  | 3       |
| Neha          | HR         | 42000  | 1       |
| Kavita        | HR         | 44000  | 2       |
| Anjali        | HR         | 40000  | 3       |
| Meera         | Marketing  | 58000  | 1       |
| Sneha         | Marketing  | 52000  | 2       |
| Rahul         | Sales      | 48000  | 1       |
| Arjun         | Sales      | 45000  | 2       |
| Amit          | Sales      | 35000  | 3       |

The actual order inside each department is determined by salary descending. (The HR rows above should therefore be ordered Kavita, Neha, Anjali.)

**Important:** `PARTITION BY department` restarts numbering for each department.

## **Example 3: Find the highest-paid employee in each department**

```
WITH ranked_employees AS (
    SELECT
        employee_name,
        department,
        salary,
        ROW_NUMBER() OVER (
            PARTITION BY department
            ORDER BY salary DESC
        ) AS rn
    FROM employees
)
SELECT *
FROM ranked_employees
WHERE rn = 1;
```

This is a very common real-world use case.

# **5. RANK()**

`RANK()` assigns ranks based on values. If two rows have the same value, they receive the same rank, and the next rank is skipped.

First, create a small dataset with duplicate salaries to understand ties.

```
CREATE TABLE ranking_demo (
    employee_name VARCHAR(50),
    salary INT
);

INSERT INTO ranking_demo VALUES
('Rohit', 75000),
('Priya', 65000),
('Amit', 65000),
('Neha', 50000),
('Rahul', 45000);
```

## **Example**

```
SELECT
    employee_name,
    salary,
    RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM ranking_demo;
```

Output:

| employee_name | salary | salary_rank |
| ------------- | ------ | ----------- |
| Rohit         | 75000  | 1           |
| Priya         | 65000  | 2           |
| Amit          | 65000  | 2           |
| Neha          | 50000  | 4           |
| Rahul         | 45000  | 5           |

Notice that rank 3 is skipped.

# **6. DENSE_RANK()**

`DENSE_RANK()` also assigns ranks, but it does not skip ranks after duplicate values.

```
SELECT
    employee_name,
    salary,
    DENSE_RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM ranking_demo;
```

Output:

| employee_name | salary | salary_rank |
| ------------- | ------ | ----------- |
| Rohit         | 75000  | 1           |
| Priya         | 65000  | 2           |
| Amit          | 65000  | 2           |
| Neha          | 50000  | 3           |
| Rahul         | 45000  | 4           |

## **Difference between ROW_NUMBER, RANK and DENSE_RANK**

| Employee | Salary | ROW_NUMBER | RANK | DENSE_RANK |
| -------- | ------ | ---------- | ---- | ---------- |
| Rohit    | 75000  | 1          | 1    | 1          |
| Priya    | 65000  | 2          | 2    | 2          |
| Amit     | 65000  | 3          | 2    | 2          |
| Neha     | 50000  | 4          | 4    | 3          |
| Rahul    | 45000  | 5          | 5    | 4          |

**Remember this:**

- `ROW_NUMBER()` – Always unique numbering.
- `RANK()` – Same rank for ties, skips next rank.
- `DENSE_RANK()` – Same rank for ties, does not skip next rank.

## **Real-world example: Find the second-highest distinct salary**

```
WITH salary_ranking AS (
    SELECT
        employee_name,
        salary,
        DENSE_RANK() OVER (
            ORDER BY salary DESC
        ) AS salary_rank
    FROM ranking_demo
)
SELECT *
FROM salary_ranking
WHERE salary_rank = 2;
```

Output:

| employee_name | salary | salary_rank |
| ------------- | ------ | ----------- |
| Priya         | 65000  | 2           |
| Amit          | 65000  | 2           |

# **7. Aggregate Window Functions**

Aggregate functions can also be used as window functions.

Important functions:

- SUM()
- AVG()
- COUNT()
- MIN()
- MAX()

## **Example 1: Department-wise average salary**

```
SELECT
    employee_name,
    department,
    salary,
    AVG(salary) OVER (
        PARTITION BY department
    ) AS avg_department_salary
FROM employees;
```

## **Example 2: Department-wise total salary**

```
SELECT
    employee_name,
    department,
    salary,
    SUM(salary) OVER (
        PARTITION BY department
    ) AS department_total_salary
FROM employees;
```

## **Example 3: Department-wise employee count**

```
SELECT
    employee_name,
    department,
    COUNT(*) OVER (
        PARTITION BY department
    ) AS total_employees
FROM employees;
```

## **Example 4: Highest salary in each department**

```
SELECT
    employee_name,
    department,
    salary,
    MAX(salary) OVER (
        PARTITION BY department
    ) AS highest_salary
FROM employees;
```

## **Example 5: Compare salary with department average**

```
WITH salary_analysis AS (
    SELECT
        employee_name,
        department,
        salary,
        AVG(salary) OVER (
            PARTITION BY department
        ) AS avg_salary
    FROM employees
)
SELECT *,
       CASE
           WHEN salary > avg_salary THEN 'Above Average'
           WHEN salary < avg_salary THEN 'Below Average'
           ELSE 'Equal Average'
       END AS salary_status
FROM salary_analysis;
```

# **8. Running Total**

A running total calculates the cumulative sum of values in a particular order.

For example:

| Sale Date | Sales | Running Total |
| --------- | ----- | ------------- |
| 01-Jan    | 1000  | 1000          |
| 02-Jan    | 2000  | 3000          |
| 03-Jan    | 1500  | 4500          |
| 04-Jan    | 3000  | 7500          |

## **Example 1: Running total of sales**

```
SELECT
    sale_id,
    sale_date,
    sales_amount,
    SUM(sales_amount) OVER (
        ORDER BY sale_date, sale_id
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS running_total
FROM sales;
```

### **Understand the frame**

| Syntax              | Meaning                        |
| ------------------- | ------------------------------ |
| UNBOUNDED PRECEDING | Start from the first row       |
| CURRENT ROW         | Stop at the current row        |
| ROWS BETWEEN        | Define which rows are included |

## **Example 2: Department-wise running salary**

```
SELECT
    employee_name,
    department,
    salary,
    SUM(salary) OVER (
        PARTITION BY department
        ORDER BY salary
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS running_salary
FROM employees;
```

## **Example 3: Running total by employee**

```
SELECT
    employee_id,
    sale_date,
    sales_amount,
    SUM(sales_amount) OVER (
        PARTITION BY employee_id
        ORDER BY sale_date, sale_id
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS employee_running_sales
FROM sales;
```

# **9. LAG() Function**

`LAG()` retrieves a value from a previous row.

It is useful for:

- Comparing current and previous month sales.
- Calculating salary changes.
- Comparing current and previous transactions.
- Finding previous order values.

## **Syntax**

```
LAG(column_name, offset, default_value)
OVER (
    ORDER BY column_name
)
```

- `column_name`: Column to retrieve.
- `offset`: How many rows back.
- `default_value`: Value returned if no previous row exists.

## **Example 1: Previous sale amount**

```
SELECT
    sale_id,
    sale_date,
    sales_amount,
    LAG(sales_amount) OVER (
        ORDER BY sale_date, sale_id
    ) AS previous_sale
FROM sales;
```

## **Example 2: Compare current and previous sales**

```
WITH sales_comparison AS (
    SELECT
        sale_id,
        sale_date,
        sales_amount,
        LAG(sales_amount) OVER (
            ORDER BY sale_date, sale_id
        ) AS previous_sale
    FROM sales
)
SELECT *,
       sales_amount - previous_sale AS difference
FROM sales_comparison;
```

## **Example 3: Previous sale of each employee**

```
SELECT
    employee_id,
    sale_date,
    sales_amount,
    LAG(sales_amount) OVER (
        PARTITION BY employee_id
        ORDER BY sale_date, sale_id
    ) AS previous_employee_sale
FROM sales;
```

# **10. LEAD() Function**

`LEAD()` retrieves a value from the next row.

It is the opposite of `LAG()`.

## **Example 1: Next sale amount**

```
SELECT
    sale_id,
    sale_date,
    sales_amount,
    LEAD(sales_amount) OVER (
        ORDER BY sale_date, sale_id
    ) AS next_sale
FROM sales;
```

## **Example 2: Compare current and next sales**

```
WITH sales_data AS (
    SELECT
        sale_id,
        sales_amount,
        LEAD(sales_amount) OVER (
            ORDER BY sale_date, sale_id
        ) AS next_sale
    FROM sales
)
SELECT *,
       next_sale - sales_amount AS difference
FROM sales_data;
```

## **Difference between LAG and LEAD**

| Function | Purpose                      |
| -------- | ---------------------------- |
| LAG()    | Retrieves previous row value |
| LEAD()   | Retrieves next row value     |

# **11. FIRST_VALUE() and LAST_VALUE()**

These functions retrieve the first or last value in a window.

## **Example 1: Highest salary in each department**

```
SELECT
    employee_name,
    department,
    salary,
    FIRST_VALUE(employee_name) OVER (
        PARTITION BY department
        ORDER BY salary DESC
    ) AS highest_paid_employee
FROM employees;
```

## **Example 2: Lowest salary in each department**

```
SELECT
    employee_name,
    department,
    salary,
    FIRST_VALUE(employee_name) OVER (
        PARTITION BY department
        ORDER BY salary ASC
    ) AS lowest_paid_employee
FROM employees;
```

## **Example 3: LAST_VALUE()**

```
SELECT
    employee_name,
    department,
    salary,
    LAST_VALUE(salary) OVER (
        PARTITION BY department
        ORDER BY salary
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND UNBOUNDED FOLLOWING
    ) AS highest_salary
FROM employees;
```

**Important:** The window frame matters with `LAST_VALUE()`. Without explicitly extending the frame to `UNBOUNDED FOLLOWING`, the last value may be the current row rather than the last row of the entire partition.

# **12. NTILE() Function**

`NTILE()` divides rows into a specified number of approximately equal groups.

For example, `NTILE(4)` divides employees into four groups based on salary.

## **Example**

```
SELECT
    employee_name,
    salary,
    NTILE(4) OVER (
        ORDER BY salary DESC
    ) AS salary_quartile
FROM employees;
```

Output will contain four groups:

| salary_quartile | Meaning              |
| --------------- | -------------------- |
| 1               | Highest salary group |
| 2               | Second salary group  |
| 3               | Third salary group   |
| 4               | Lowest salary group  |

## **Real-world use**

Businesses can divide customers into four spending groups or employees into performance quartiles.

# **13. PERCENT_RANK() and CUME_DIST()**

These functions help calculate relative positions in a dataset.

## **13.1 PERCENT_RANK()**

Returns the relative rank of a row, from 0 to 1.

```
SELECT
    employee_name,
    salary,
    ROUND(
        PERCENT_RANK() OVER (
            ORDER BY salary
        ), 2
    ) AS percent_rank
FROM employees;
```

Formula:

\\[ \text{PERCENT\\\_RANK} = \frac{\text{RANK}-1}{\text{Total Rows}-1} \\]

## **13.2 CUME_DIST()**

Returns the proportion of rows whose values are less than or equal to the current row's value, according to the ordering.

```
SELECT
    employee_name,
    salary,
    ROUND(
        CUME_DIST() OVER (
            ORDER BY salary
        ), 2
    ) AS cumulative_distribution
FROM employees;
```

# **14. Moving Average**

A moving average calculates the average of a fixed number of recent rows.

Example: Calculate the average sales of the current transaction and previous two transactions.

```
SELECT
    sale_id,
    sale_date,
    sales_amount,
    ROUND(
        AVG(sales_amount) OVER (
            ORDER BY sale_date, sale_id
            ROWS BETWEEN 2 PRECEDING
            AND CURRENT ROW
        ), 2
    ) AS moving_average
FROM sales;
```

### **Understand the frame**

| Clause       | Meaning                     |
| ------------ | --------------------------- |
| 2 PRECEDING  | Two rows before current row |
| CURRENT ROW  | Current row                 |
| ROWS BETWEEN | Defines the frame           |

The first row will average only one row, the second row two rows, and subsequent rows three rows.

# **15. PARTITION BY vs ORDER BY**

These two clauses are important in window functions.

| PARTITION BY                          | ORDER BY                                |
| ------------------------------------- | --------------------------------------- |
| Divides data into groups              | Sorts data inside the window            |
| Can restart numbering                 | Determines sequence                     |
| Similar to grouping, but retains rows | Controls ranking and calculations       |
| Optional                              | Depends on the function and calculation |

Example:

```
SELECT
    employee_name,
    department,
    salary,
    RANK() OVER (
        PARTITION BY department
        ORDER BY salary DESC
    ) AS dept_rank
FROM employees;
```

Here:

- `PARTITION BY department` creates a separate ranking group for each department.
- `ORDER BY salary DESC` ranks employees from highest to lowest salary.

# **16. Real-World Business Examples**

## **Example 1: Find the top three employees by salary**

```
WITH salary_ranking AS (
    SELECT
        employee_name,
        department,
        salary,
        DENSE_RANK() OVER (
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees
)
SELECT *
FROM salary_ranking
WHERE salary_rank <= 3;
```

## **Example 2: Find the top two employees in each department**

```
WITH department_ranking AS (
    SELECT
        employee_name,
        department,
        salary,
        ROW_NUMBER() OVER (
            PARTITION BY department
            ORDER BY salary DESC
        ) AS rn
    FROM employees
)
SELECT *
FROM department_ranking
WHERE rn <= 2;
```

## **Example 3: Calculate employee sales percentage**

```
SELECT
    employee_id,
    sales_amount,
    ROUND(
        sales_amount * 100 /
        SUM(sales_amount) OVER (), 2
    ) AS sales_percentage
FROM sales;
```

## **Example 4: Find the difference between each employee's salary and department average**

```
SELECT
    employee_name,
    department,
    salary,
    ROUND(
        salary - AVG(salary) OVER (
            PARTITION BY department
        ), 2
    ) AS difference_from_average
FROM employees;
```

## **Example 5: Monthly sales growth**

```
WITH monthly_sales AS (
    SELECT
        DATE_FORMAT(sale_date, '%Y-%m') AS sales_month,
        SUM(sales_amount) AS total_sales
    FROM sales
    GROUP BY DATE_FORMAT(sale_date, '%Y-%m')
),

sales_comparison AS (
    SELECT
        sales_month,
        total_sales,
        LAG(total_sales) OVER (
            ORDER BY sales_month
        ) AS previous_month_sales
    FROM monthly_sales
)

SELECT
    sales_month,
    total_sales,
    previous_month_sales,
    ROUND(
        (total_sales - previous_month_sales) /
        NULLIF(previous_month_sales, 0) * 100, 2
    ) AS growth_percentage
FROM sales_comparison;
```

# **17. Window Functions Quick Reference**

| Function       | Purpose                 | Example Use                                |
| -------------- | ----------------------- | ------------------------------------------ |
| ROW_NUMBER()   | Unique row number       | Serial number                              |
| RANK()         | Ranking with gaps       | Competition ranking                        |
| DENSE_RANK()   | Ranking without gaps    | Second-highest salary                      |
| SUM() OVER     | Window sum              | Running total                              |
| AVG() OVER     | Window average          | Department average                         |
| COUNT() OVER   | Window count            | Department employee count                  |
| MIN() OVER     | Minimum value           | Lowest salary                              |
| MAX() OVER     | Maximum value           | Highest salary                             |
| LAG()          | Previous row            | Previous month sales                       |
| LEAD()         | Next row                | Next transaction                           |
| FIRST_VALUE()  | First row value         | Highest-paid employee                      |
| LAST_VALUE()   | Last row value          | Lowest/highest value depending on ordering |
| NTILE()        | Divide rows into groups | Quartiles                                  |
| PERCENT_RANK() | Relative rank           | Salary percentile                          |
| CUME_DIST()    | Cumulative distribution | Relative distribution                      |

# **18. Practice Questions**

Use the `employees` and `sales` tables. Try writing each query independently.

## **Basic Level**

| No. | Question                                                    |
| --- | ----------------------------------------------------------- |
| 1   | Assign a row number to all employees based on salary.       |
| 2   | Rank employees based on salary.                             |
| 3   | Calculate department-wise average salary.                   |
| 4   | Calculate department-wise total salary.                     |
| 5   | Find the highest salary in each department.                 |
| 6   | Find the lowest salary in each department.                  |
| 7   | Count employees in each department using a window function. |
| 8   | Assign row numbers to sales ordered by sale date.           |

## **Intermediate Level**

| No. | Question                                                                 |
| --- | ------------------------------------------------------------------------ |
| 9   | Find the highest-paid employee in each department.                       |
| 10  | Find the second-highest salary using DENSE_RANK().                       |
| 11  | Find the top two employees from each department.                         |
| 12  | Calculate running total of sales.                                        |
| 13  | Calculate employee-wise running sales.                                   |
| 14  | Find previous sales amount using LAG().                                  |
| 15  | Find next sales amount using LEAD().                                     |
| 16  | Calculate the difference between employee salary and department average. |
| 17  | Divide employees into four salary groups using NTILE().                  |
| 18  | Find the first sale and last sale amount for each employee.              |

## **Advanced Level**

| No. | Question                                                                                                       |
| --- | -------------------------------------------------------------------------------------------------------------- |
| 19  | Calculate monthly sales growth percentage.                                                                     |
| 20  | Calculate a three-transaction moving average.                                                                  |
| 21  | Find the top three sales employees overall.                                                                    |
| 22  | Find the top-performing employee in every department based on total sales.                                     |
| 23  | Calculate each employee's percentage contribution to total sales.                                              |
| 24  | Find employees earning more than their department's average salary.                                            |
| 25  | Find employees whose salary is greater than the previous employee's salary within the same department ranking. |
| 26  | Calculate running total of sales separately for each employee.                                                 |
| 27  | Calculate cumulative distribution of employee salaries.                                                        |
| 28  | Find the difference between current month's sales and previous month's sales.                                  |
| 29  | Find employees whose salary ranks in the top 25% of the company using NTILE().                                 |
| 30  | Create a complete employee performance report using CTE, JOIN, CASE and window functions.                      |

# **19. Interview Questions**

**Q1. What is a window function?**

A window function performs calculations over related rows while retaining individual rows in the output.

**Q2. What is the purpose of OVER()?**

It defines the window or set of rows used by the window function.

**Q3. What is PARTITION BY?**

It divides rows into groups for independent window calculations.

**Q4. What is the difference between GROUP BY and PARTITION BY?**

GROUP BY combines records into groups. PARTITION BY divides records into windows while retaining individual rows.

**Q5. What is the difference between ROW_NUMBER(), RANK() and DENSE_RANK()?**

ROW_NUMBER assigns unique numbers. RANK allows ties and skips subsequent ranks. DENSE_RANK allows ties without skipping ranks.

**Q6. What is LAG()?**

It retrieves a value from a previous row.

**Q7. What is LEAD()?**

It retrieves a value from a subsequent row.

**Q8. What is a running total?**

A cumulative sum calculated progressively across ordered rows.

**Q9. What is a moving average?**

An average calculated over a defined frame of recent rows.

**Q10. Can we use window functions with CTEs?**

Yes. A window function can be calculated inside a CTE, and the outer query can filter its result.

**Q11. Can we use a window function directly in WHERE?**

No. In MySQL, calculate it in a CTE or derived table, then filter it in the outer query.

**Q12. What is NTILE()?**

It divides ordered rows into a specified number of approximately equal groups.

**Q13. What is the difference between ROWS and RANGE?**

ROWS defines a frame based on physical row positions. RANGE defines a frame based on ordering values and their peers.

**Q14. What is FIRST_VALUE()?**

It returns the first value in the window frame.

**Q15. What is LAST_VALUE()?**

It returns the last value in the window frame. The frame definition determines which row is considered last.

