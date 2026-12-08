# **MySQL Stored Procedures and User Defined Functions (UDF)**

We will learn both topics using one common database: **CompanyDB**.

First, understand the difference:

- **Stored Procedure:** Used to perform database operations such as SELECT, INSERT, UPDATE and DELETE.
- **User Defined Function (UDF):** A function created by the user to perform a calculation or return a specific value.

In MySQL, a user-defined function is created using `CREATE FUNCTION`.

# **Part 1: Common Database and Dataset**

## **1. Create Database**

```
CREATE DATABASE CompanyDB;

USE CompanyDB;
```

## **2. Create Employees Table**

```
CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    EmpName VARCHAR(50),
    Department VARCHAR(30),
    Salary DECIMAL(10,2),
    City VARCHAR(30)
);
```

## **3. Insert Sample Data**

```
INSERT INTO Employees VALUES
(1, 'Rohit', 'IT', 45000, 'Mumbai'),
(2, 'Amit', 'HR', 35000, 'Pune'),
(3, 'Priya', 'IT', 55000, 'Mumbai'),
(4, 'Neha', 'Sales', 30000, 'Delhi'),
(5, 'Rahul', 'HR', 40000, 'Pune'),
(6, 'Sneha', 'Sales', 50000, 'Mumbai'),
(7, 'Karan', 'IT', 60000, 'Delhi'),
(8, 'Pooja', 'HR', 32000, 'Mumbai');
```

Check data:

```
SELECT * FROM Employees;
```

# **Part 2: Stored Procedures**

## **1. What is a Stored Procedure?**

A stored procedure is a group of SQL statements saved inside a database. We can execute it whenever required.

**Example:** Instead of writing the same employee SELECT query repeatedly, create a procedure once and execute it using `CALL`.

## **2. Create a Simple Stored Procedure**

Requirement: Display all employees.

```
DELIMITER //

CREATE PROCEDURE GetEmployees()
BEGIN
    SELECT * FROM Employees;
END //

DELIMITER ;
```

Execute:

```
CALL GetEmployees();
```

## **3. Stored Procedure with IN Parameter**

An `IN` parameter accepts a value from the user.

Requirement: Display employees according to department.

```
DELIMITER //

CREATE PROCEDURE GetDepartmentEmployees(
    IN DeptName VARCHAR(30)
)
BEGIN
    SELECT *
    FROM Employees
    WHERE Department = DeptName;
END //

DELIMITER ;
```

Execute:

```
CALL GetDepartmentEmployees('IT');
```

Try:

```
CALL GetDepartmentEmployees('HR');

CALL GetDepartmentEmployees('Sales');
```

## **4. Stored Procedure with Multiple Parameters**

Requirement: Display employees whose salary is greater than a given amount and who belong to a particular city.

```
DELIMITER //

CREATE PROCEDURE SearchEmployees(
    IN MinSalary DECIMAL(10,2),
    IN EmpCity VARCHAR(30)
)
BEGIN
    SELECT *
    FROM Employees
    WHERE Salary >= MinSalary
    AND City = EmpCity;
END //

DELIMITER ;
```

Execute:

```
CALL SearchEmployees(40000, 'Mumbai');
```

## **5. Stored Procedure with OUT Parameter**

An `OUT` parameter returns a value from the procedure.

Requirement: Find the total number of employees.

```
DELIMITER //

CREATE PROCEDURE TotalEmployees(
    OUT Total INT
)
BEGIN
    SELECT COUNT(*)
    INTO Total
    FROM Employees;
END //

DELIMITER ;
```

Execute:

```
CALL TotalEmployees(@EmployeeCount);

SELECT @EmployeeCount;
```

Output:

```
8
```

## **6. Stored Procedure with INOUT Parameter**

An `INOUT` parameter accepts an input value and returns a modified value.

Requirement: Increase a salary by 10%.

```
DELIMITER //

CREATE PROCEDURE IncreaseSalary(
    INOUT SalaryAmount DECIMAL(10,2)
)
BEGIN
    SET SalaryAmount = SalaryAmount * 1.10;
END //

DELIMITER ;
```

Execute:

```
SET @Salary = 40000;

CALL IncreaseSalary(@Salary);

SELECT @Salary;
```

Output:

```
44000
```

## **7. Stored Procedure with INSERT**

Requirement: Add a new employee.

```
DELIMITER //

CREATE PROCEDURE AddEmployee(
    IN ID INT,
    IN EName VARCHAR(50),
    IN Dept VARCHAR(30),
    IN EmpSalary DECIMAL(10,2),
    IN EmpCity VARCHAR(30)
)
BEGIN
    INSERT INTO Employees
    VALUES (ID, EName, Dept, EmpSalary, EmpCity);
END //

DELIMITER ;
```

Execute:

```
CALL AddEmployee(
    9,
    'Vikas',
    'IT',
    42000,
    'Pune'
);
```

Check:

```
SELECT * FROM Employees;
```

## **8. Stored Procedure with UPDATE**

Requirement: Update employee salary using EmpID.

```
DELIMITER //

CREATE PROCEDURE UpdateSalary(
    IN ID INT,
    IN NewSalary DECIMAL(10,2)
)
BEGIN
    UPDATE Employees
    SET Salary = NewSalary
    WHERE EmpID = ID;
END //

DELIMITER ;
```

Execute:

```
CALL UpdateSalary(1, 60000);
```

## **9. Stored Procedure with DELETE**

Requirement: Delete employee using EmpID.

```
DELIMITER //

CREATE PROCEDURE DeleteEmployee(
    IN ID INT
)
BEGIN
    DELETE FROM Employees
    WHERE EmpID = ID;
END //

DELIMITER ;
```

Execute:

```
CALL DeleteEmployee(9);
```

## **10. Manage Stored Procedures**

| Command               | Purpose                   |
| --------------------- | ------------------------- |
| SHOW PROCEDURE STATUS | Display procedures        |
| SHOW CREATE PROCEDURE | View procedure definition |
| DROP PROCEDURE        | Delete procedure          |
| CALL                  | Execute procedure         |

Example:

```
SHOW CREATE PROCEDURE GetEmployees;

DROP PROCEDURE IF EXISTS GetEmployees;
```

# **Part 3: User Defined Functions (UDF)**

## **1. What is a User Defined Function?**

A User Defined Function is a function created by the developer to perform a specific task and return a value.

MySQL already provides built-in functions such as:

```
SELECT SUM(Salary) FROM Employees;

SELECT MAX(Salary) FROM Employees;

SELECT UPPER(EmpName) FROM Employees;
```

But sometimes built-in functions do not meet our requirements.

In that case, we create our own functions.

Examples:

- Calculate annual salary.
- Calculate bonus.
- Calculate tax.
- Generate salary categories.
- Calculate employee experience.

## **2. Create Your First User Defined Function**

Requirement: Calculate annual salary.

Formula:

$$\text{Annual Salary} = \text{Monthly Salary} \times 12$$

Create function:

```
DELIMITER //

CREATE FUNCTION AnnualSalary(
    MonthlySalary DECIMAL(10,2)
)
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    RETURN MonthlySalary * 12;
END //

DELIMITER ;
```

Execute:

```
SELECT AnnualSalary(45000);
```

Output:

```
540000
```

**Important syntax:**

| Keyword         | Purpose                      |
| --------------- | ---------------------------- |
| CREATE FUNCTION | Creates function             |
| RETURNS         | Specifies return data type   |
| DETERMINISTIC   | Same input gives same result |
| RETURN          | Returns the calculated value |

## **3. Function with Table Data**

Requirement: Calculate annual salary for every employee.

```
SELECT
    EmpName,
    Salary,
    AnnualSalary(Salary) AS YearlySalary
FROM Employees;
```

The function executes for each employee's salary value.

## **4. Function with IF ELSE**

Requirement: Categorize employees based on salary.

| Salary         | Category |
| -------------- | -------- |
| 50000 or above | High     |
| 40000–49999    | Medium   |
| Below 40000    | Low      |

Create function:

```
DELIMITER //

CREATE FUNCTION SalaryCategory(
    EmpSalary DECIMAL(10,2)
)
RETURNS VARCHAR(20)
DETERMINISTIC
BEGIN
    DECLARE Result VARCHAR(20);

    IF EmpSalary >= 50000 THEN
        SET Result = 'High';

    ELSEIF EmpSalary >= 40000 THEN
        SET Result = 'Medium';

    ELSE
        SET Result = 'Low';

    END IF;

    RETURN Result;
END //

DELIMITER ;
```

Execute:

```
SELECT
    EmpName,
    Salary,
    SalaryCategory(Salary) AS Category
FROM Employees;
```

## **5. Function to Calculate Bonus**

Requirement: Calculate a 10% bonus on salary.

Formula:

\\[ Bonus = Salary \times 10\\% \\]

Create function:

```
DELIMITER //

CREATE FUNCTION CalculateBonus(
    EmpSalary DECIMAL(10,2)
)
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    RETURN EmpSalary * 0.10;
END //

DELIMITER ;
```

Execute:

```
SELECT
    EmpName,
    Salary,
    CalculateBonus(Salary) AS Bonus
FROM Employees;
```

## **6. Function to Calculate Salary After Bonus**

Requirement: Calculate salary including a 10% bonus.

```
DELIMITER //

CREATE FUNCTION SalaryWithBonus(
    EmpSalary DECIMAL(10,2)
)
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    RETURN EmpSalary + (EmpSalary * 0.10);
END //

DELIMITER ;
```

Execute:

```
SELECT
    EmpName,
    Salary,
    SalaryWithBonus(Salary) AS FinalSalary
FROM Employees;
```

## **7. Function with Multiple Parameters**

Requirement: Calculate salary after a given percentage increment.

```
DELIMITER //

CREATE FUNCTION IncrementSalary(
    EmpSalary DECIMAL(10,2),
    IncrementPercent DECIMAL(5,2)
)
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    RETURN EmpSalary + (EmpSalary * IncrementPercent / 100);
END //

DELIMITER ;
```

Execute:

```
SELECT IncrementSalary(40000, 15);
```

Output:

```
46000
```

You can also use it with table data:

```
SELECT
    EmpName,
    Salary,
    IncrementSalary(Salary, 15) AS NewSalary
FROM Employees;
```

## **8. Manage User Defined Functions**

| Command               | Purpose                  |
| --------------------- | ------------------------ |
| SHOW FUNCTION STATUS  | Display functions        |
| SHOW CREATE FUNCTION  | View function definition |
| DROP FUNCTION         | Delete function          |
| SELECT FunctionName() | Execute function         |

Example:

```
SHOW CREATE FUNCTION AnnualSalary;

DROP FUNCTION IF EXISTS AnnualSalary;
```

# **Part 4: Stored Procedure vs User Defined Function**

| Basis                | Stored Procedure       | User Defined Function      |
| -------------------- | ---------------------- | -------------------------- |
| Creation             | CREATE PROCEDURE       | CREATE FUNCTION            |
| Execution            | CALL                   | SELECT or SQL expression   |
| Return value         | Not mandatory          | Mandatory                  |
| RETURN statement     | Not required           | Required                   |
| Parameters           | IN, OUT, INOUT         | IN only in MySQL           |
| SELECT query         | Can return result sets | Returns a value            |
| INSERT/UPDATE/DELETE | Supported              | Restricted                 |
| Main purpose         | Perform operations     | Calculate or return values |
| Transaction control  | Supported              | Not permitted              |

**Remember for interviews**

**Stored Procedure**

```
CALL GetEmployees();
```

Performs operations

**Function**

```
SELECT AnnualSalary(45000);
```

Returns a value

# **Part 5: Student Practice Questions**

Use the same `CompanyDB` database.

## **A. Stored Procedure Practical**

| No. | Question                             | Concept          |
| --- | ------------------------------------ | ---------------- |
| 1   | Display all employees                | Basic Procedure  |
| 2   | Display IT department employees      | IN Parameter     |
| 3   | Find employees earning above ₹40,000 | IN Parameter     |
| 4   | Count employees department-wise      | GROUP BY         |
| 5   | Find the highest-paid employee       | ORDER BY / LIMIT |
| 6   | Insert a new employee                | INSERT           |
| 7   | Update employee salary               | UPDATE           |
| 8   | Delete employee using EmpID          | DELETE           |
| 9   | Return total employee count          | OUT              |
| 10  | Increase input salary by 20%         | INOUT            |

## **B. User Defined Function Practical**

| No. | Question                                                         | Expected Result         |
| --- | ---------------------------------------------------------------- | ----------------------- |
| 1   | Create a function to calculate annual salary                     | Salary × 12             |
| 2   | Create a function to calculate 15% bonus                         | Salary × 15%            |
| 3   | Create a function to calculate 5% deduction                      | Salary − 5%             |
| 4   | Create a function to categorize salary                           | High / Medium / Low     |
| 5   | Create a function to calculate salary after increment            | Salary + Increment      |
| 6   | Create a function to calculate monthly salary from annual salary | Annual ÷ 12             |
| 7   | Create a function to check salary eligibility                    | Eligible / Not Eligible |
| 8   | Create a function to calculate a 10% tax amount                  | Salary × 10%            |

## **C. Interview Questions**

1. What is a stored procedure?
2. What is a user-defined function?
3. What is the difference between a built-in function and a user-defined function?
4. Why does a function require a RETURN statement?
5. Can we use a function inside a SELECT query?
6. What is the difference between IN, OUT and INOUT?
7. Can a stored procedure return multiple result sets?
8. Can a MySQL function modify a database table?
9. What is DETERMINISTIC?
10. When should we use a stored procedure instead of a function?

**Teaching sequence:** Complete Stored Procedures first, then User Defined Functions, and finally solve both practice sets. This will help students understand the difference through actual SQL implementation.
