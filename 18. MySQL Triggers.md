# **MySQL Triggers**

## **1. What is a Trigger?**

A **Trigger** is a database object that automatically executes SQL statements when a specific event occurs on a table.

In simple words:

When you INSERT, UPDATE, or DELETE a record, MySQL can automatically execute another SQL operation using a Trigger.

**Example:**

Suppose you have a `Students` table.

- When a new student is inserted, automatically save the registration details in an audit table.
- When a student's fee is updated, automatically maintain a fee history.
- When a student is deleted, automatically store the deleted record.

You don't need to execute these additional queries manually.

## **2. Types of Triggers**

MySQL supports six types of triggers based on the event and execution timing.

| Timing | Event  | Purpose                       |
| ------ | ------ | ----------------------------- |
| BEFORE | INSERT | Execute before inserting data |
| AFTER  | INSERT | Execute after inserting data  |
| BEFORE | UPDATE | Execute before updating data  |
| AFTER  | UPDATE | Execute after updating data   |
| BEFORE | DELETE | Execute before deleting data  |
| AFTER  | DELETE | Execute after deleting data   |

**Important:** MySQL does not support INSTEAD OF triggers.

## **3. Create a Common Database**

We will use a student management database throughout this tutorial.

### **Step 1: Create Database**

```
CREATE DATABASE trigger_db;

USE trigger_db;
```

### **Step 2: Create Students Table**

```
CREATE TABLE students (
    student_id INT PRIMARY KEY AUTO_INCREMENT,
    student_name VARCHAR(50),
    course VARCHAR(50),
    fees DECIMAL(10,2),
    status VARCHAR(20)
);
```

### **Step 3: Insert Sample Data**

```
INSERT INTO students
(student_name, course, fees, status)
VALUES
('Rohit', 'Python', 15000, 'Active'),
('Amit', 'SQL', 10000, 'Active'),
('Priya', 'Power BI', 18000, 'Active'),
('Neha', 'Excel', 8000, 'Active'),
('Rahul', 'Python', 15000, 'Active');
```

### **View Data**

```
SELECT * FROM students;
```

| student_id | student_name | course   | fees  | status |
| ---------- | ------------ | -------- | ----- | ------ |
| 1          | Rohit        | Python   | 15000 | Active |
| 2          | Amit         | SQL      | 10000 | Active |
| 3          | Priya        | Power BI | 18000 | Active |
| 4          | Neha         | Excel    | 8000  | Active |
| 5          | Rahul        | Python   | 15000 | Active |

## **4. BEFORE INSERT Trigger**

A BEFORE INSERT trigger executes before a new record is inserted into a table.

**Example:** Automatically ensure that student fees cannot be negative.

### **Create Trigger**

```
DELIMITER //

CREATE TRIGGER before_student_insert
BEFORE INSERT ON students
FOR EACH ROW
BEGIN

    IF NEW.fees < 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Fees cannot be negative';
    END IF;

END //

DELIMITER ;
```

### **Insert Valid Data**

```
INSERT INTO students
(student_name, course, fees, status)
VALUES
('Karan', 'Python', 12000, 'Active');
```

Record inserted

### **Insert Invalid Data**

```
INSERT INTO students
(student_name, course, fees, status)
VALUES
('Vikas', 'SQL', -5000, 'Active');
```

**Output:** Error: Fees cannot be negative.

**Understand NEW:**

- `NEW.fees` means the fees value of the new record.
- `NEW.student_name` means the new student's name.

## **5. AFTER INSERT Trigger**

An AFTER INSERT trigger executes after a new record is successfully inserted.

**Example:** Whenever a new student registers, automatically store the registration details in another table.

### **Step 1: Create Audit Table**

```
CREATE TABLE student_logs (
    log_id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT,
    student_name VARCHAR(50),
    action_type VARCHAR(30),
    action_date DATETIME
);
```

### **Step 2: Create Trigger**

```
DELIMITER //

CREATE TRIGGER after_student_insert
AFTER INSERT ON students
FOR EACH ROW
BEGIN

    INSERT INTO student_logs
    (student_id, student_name, action_type, action_date)
    VALUES
    (NEW.student_id, NEW.student_name,
     'NEW STUDENT', NOW());

END //

DELIMITER ;
```

### **Step 3: Insert New Student**

```
INSERT INTO students
(student_name, course, fees, status)
VALUES
('Pooja', 'Excel', 9000, 'Active');
```

### **Step 4: Check Audit Table**

```
SELECT * FROM student_logs;
```

The trigger automatically inserts Pooja's registration details into `student_logs`.

Automatic logging

**Real-world application:** User registration logs, order creation logs, employee registration history.

## **6. BEFORE UPDATE Trigger**

A BEFORE UPDATE trigger executes before an existing record is updated.

**Example:** Prevent student fees from being reduced below zero.

```
DELIMITER //

CREATE TRIGGER before_student_update
BEFORE UPDATE ON students
FOR EACH ROW
BEGIN

    IF NEW.fees < 0 THEN

        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Updated fees cannot be negative';

    END IF;

END //

DELIMITER ;
```

### **Update Fees**

```
UPDATE students
SET fees = 20000
WHERE student_id = 1;
```

The trigger checks the new fees before allowing the update.

**Understand OLD and NEW:**

| Keyword   | Meaning                     |
| --------- | --------------------------- |
| OLD.fees  | Existing fees before update |
| NEW\.fees | Updated fees                |

## **7. AFTER UPDATE Trigger**

An AFTER UPDATE trigger executes after an existing record is updated.

**Example:** Maintain a history of student fee changes.

### **Step 1: Create Fee History Table**

```
CREATE TABLE fee_history (
    history_id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT,
    old_fees DECIMAL(10,2),
    new_fees DECIMAL(10,2),
    changed_date DATETIME
);
```

### **Step 2: Create Trigger**

```
DELIMITER //

CREATE TRIGGER after_student_update
AFTER UPDATE ON students
FOR EACH ROW
BEGIN

    IF OLD.fees <> NEW.fees THEN

        INSERT INTO fee_history
        (student_id, old_fees, new_fees, changed_date)
        VALUES
        (OLD.student_id, OLD.fees,
         NEW.fees, NOW());

    END IF;

END //

DELIMITER ;
```

### **Step 3: Update Fees**

```
UPDATE students
SET fees = 22000
WHERE student_id = 1;
```

### **Step 4: Check History**

```
SELECT * FROM fee_history;
```

Example result:

| history_id | student_id | old_fees | new_fees |
| ---------- | ---------- | -------- | -------- |
| 1          | 1          | 15000    | 22000    |

**Real-world application:** Salary history, product price history, employee changes, customer data changes.

## **8. BEFORE DELETE Trigger**

A BEFORE DELETE trigger executes before deleting a record.

**Example:** Prevent deletion of students who have an active status.

```
DELIMITER //

CREATE TRIGGER before_student_delete
BEFORE DELETE ON students
FOR EACH ROW
BEGIN

    IF OLD.status = 'Active' THEN

        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Cannot delete active students';

    END IF;

END //

DELIMITER ;
```

### **Try Deleting an Active Student**

```
DELETE FROM students
WHERE student_id = 1;
```

**Output:** Cannot delete active students.

The trigger blocks the deletion.

## **9. AFTER DELETE Trigger**

An AFTER DELETE trigger executes after a record is successfully deleted.

**Example:** Maintain a record of deleted students.

### **Step 1: Create Deleted Students Table**

```
CREATE TABLE deleted_students (
    student_id INT,
    student_name VARCHAR(50),
    course VARCHAR(50),
    fees DECIMAL(10,2),
    deleted_date DATETIME
);
```

### **Step 2: Create Trigger**

```
DELIMITER //

CREATE TRIGGER after_student_delete
AFTER DELETE ON students
FOR EACH ROW
BEGIN

    INSERT INTO deleted_students
    (student_id, student_name, course, fees, deleted_date)
    VALUES
    (OLD.student_id, OLD.student_name,
     OLD.course, OLD.fees, NOW());

END //

DELIMITER ;
```

### **Step 3: Delete an Inactive Student**

First, change a student's status:

```
UPDATE students
SET status = 'Inactive'
WHERE student_id = 2;
```

Now delete the student:

```
DELETE FROM students
WHERE student_id = 2;
```

### **Step 4: Check Deleted Records**

```
SELECT * FROM deleted_students;
```

The deleted student's details are automatically saved.

## **10. OLD vs NEW in MySQL Triggers**

This is one of the most important concepts in triggers.

| Operation | OLD           | NEW           |
| --------- | ------------- | ------------- |
| INSERT    | Not available | Available     |
| UPDATE    | Available     | Available     |
| DELETE    | Available     | Not available |

Remember:

- `NEW` refers to the incoming or updated record.
- `OLD` refers to the existing or deleted record.

## **11. Trigger Syntax**

General syntax:

```
DELIMITER //

CREATE TRIGGER trigger_name
BEFORE | AFTER INSERT | UPDATE | DELETE
ON table_name
FOR EACH ROW

BEGIN

    -- SQL statements

END //

DELIMITER ;
```

**Important concepts:**

- `DELIMITER`: Temporarily changes the SQL statement delimiter so MySQL can parse the complete trigger body.
- `FOR EACH ROW`: Executes the trigger separately for every affected row.
- `SIGNAL`: Generates an error to stop the triggering operation.
- `NOW()`: Returns the current date and time.

## **12. Manage Triggers**

### **Show All Triggers**

```
SHOW TRIGGERS;
```

### **View Trigger Definition**

```
SHOW CREATE TRIGGER after_student_insert;
```

### **Delete a Trigger**

```
DROP TRIGGER after_student_insert;
```

## **13. Practical Exercises**

Use the same `trigger_db` database and `students` table.

| No. | Practical Question                                                       | Trigger Type  |
| --- | ------------------------------------------------------------------------ | ------------- |
| 1   | Automatically convert student names into uppercase before inserting.     | BEFORE INSERT |
| 2   | Automatically save new student details in a log table.                   | AFTER INSERT  |
| 3   | Prevent fees from being updated to less than 1000.                       | BEFORE UPDATE |
| 4   | Store old and new course names whenever a course changes.                | AFTER UPDATE  |
| 5   | Prevent deletion of students whose fees are greater than 10000.          | BEFORE DELETE |
| 6   | Store deleted student details in another table.                          | AFTER DELETE  |
| 7   | Automatically set student status to Active when inserting a new student. | BEFORE INSERT |
| 8   | Maintain a history of every student fee modification.                    | AFTER UPDATE  |

## **14. Interview Questions with Answers**

**Q1. What is a Trigger in MySQL?**

A trigger is a database object that automatically executes when INSERT, UPDATE, or DELETE events occur on a table.

**Q2. What are the six types of MySQL triggers?**

BEFORE INSERT, AFTER INSERT, BEFORE UPDATE, AFTER UPDATE, BEFORE DELETE, AFTER DELETE.

**Q3. What is the difference between BEFORE and AFTER triggers?**

BEFORE triggers execute before the triggering operation. AFTER triggers execute after the operation succeeds.

**Q4. What is the difference between OLD and NEW?**

OLD refers to the existing or deleted record, whereas NEW refers to the incoming or updated record.

**Q5. Can we use SELECT statements inside triggers?**

Yes, SELECT statements can be used inside triggers, subject to MySQL restrictions. However, a trigger cannot return a result set directly to the client.

**Q6. Can we call a stored procedure inside a trigger?**

Yes, but the called procedure must not use statements prohibited in triggers, such as transaction-control statements.

**Q7. Can we manually execute a trigger?**

No. Triggers execute automatically when their associated table event occurs.

**Q8. Can one table have multiple triggers?**

Yes. A table can have multiple triggers for the same event and timing, subject to MySQL's trigger rules.

## **15. Trigger vs Stored Procedure vs Function**

| Feature                     | Trigger           | Stored Procedure                                      | Function                    |
| --------------------------- | ----------------- | ----------------------------------------------------- | --------------------------- |
| Execution                   | Automatically     | Manually or through CALL                              | Used in SQL expressions     |
| CALL required               | No                | Yes                                                   | No                          |
| Return value                | No direct return  | Can return results through OUT parameters/result sets | Returns a value             |
| Associated with table event | Yes               | No                                                    | No                          |
| Main purpose                | Automatic actions | Perform tasks                                         | Calculate and return values |

**Practical understanding:**

- Trigger: Automatically save student fee changes.
- Stored Procedure: Generate a student fee report.
- Function: Calculate a student's remaining fees.
