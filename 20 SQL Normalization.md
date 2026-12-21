# **SQL Normalization**

## **1. What is Normalization?**

**Normalization** is the process of organizing data into multiple related tables to reduce data duplication and maintain data consistency.

In simple words:

- Avoid storing the same information repeatedly.
- Divide large tables into smaller related tables.
- Connect tables using Primary Keys and Foreign Keys.
- Make INSERT, UPDATE and DELETE operations easier and safer.

### **Real-world example**

Suppose a college stores student information in one table.

| Student ID | Student Name | Course | Teacher |
| ---------- | ------------ | ------ | ------- |
| 1          | Rohit        | Python | Amit    |
| 2          | Priya        | Python | Amit    |
| 3          | Rahul        | SQL    | Neha    |
| 4          | Sneha        | SQL    | Neha    |

Notice that the course and teacher information is repeated.

If the Python teacher changes, we need to update multiple records.

Normalization helps solve this problem.

# **2. Create Database and Original Dataset**

We will use a college database to understand:

1. UNF – Unnormalized Form
2. 1NF – First Normal Form
3. 2NF – Second Normal Form
4. 3NF – Third Normal Form

```
CREATE DATABASE normalization_db;

USE normalization_db;
```

## **Step 1: Create an Unnormalized Table**

```
CREATE TABLE student_data (
    student_id INT,
    student_name VARCHAR(50),
    courses VARCHAR(200),
    teachers VARCHAR(200),
    fees DECIMAL(10,2)
);
```

Insert sample data:

```
INSERT INTO student_data VALUES
(1, 'Rohit', 'Python, SQL', 'Amit, Neha', 15000),
(2, 'Priya', 'Python, Excel', 'Amit, Karan', 18000),
(3, 'Rahul', 'SQL', 'Neha', 8000),
(4, 'Sneha', 'Excel, Power BI', 'Karan, Pooja', 16000);
```

Check data:

```
SELECT * FROM student_data;
```

| Student ID | Student Name | Courses         | Teachers     | Fees  |
| ---------- | ------------ | --------------- | ------------ | ----- |
| 1          | Rohit        | Python, SQL     | Amit, Neha   | 15000 |
| 2          | Priya        | Python, Excel   | Amit, Karan  | 18000 |
| 3          | Rahul        | SQL             | Neha         | 8000  |
| 4          | Sneha        | Excel, Power BI | Karan, Pooja | 16000 |

This is an example of an **Unnormalized Form (UNF)** because multiple values are stored in individual cells.

# **3. First Normal Form (1NF)**

## **What is 1NF?**

A table is in First Normal Form when:

1. Each cell contains only one value.
2. There are no repeating groups or multiple values in a column.
3. Each record can be uniquely identified.

### **Problem in Our Dataset**

Look at Rohit's record:

| Student ID | Student Name | Courses     |
| ---------- | ------------ | ----------- |
| 1          | Rohit        | Python, SQL |

The Courses column contains two values.

This violates 1NF.

### **Solution: Convert into 1NF**

Create a new table where each student-course combination gets a separate row.

```
CREATE TABLE student_courses_1nf (
    student_id INT,
    student_name VARCHAR(50),
    course_name VARCHAR(50),
    teacher_name VARCHAR(50),
    fees DECIMAL(10,2),
    PRIMARY KEY (student_id, course_name)
);
```

Insert normalized data:

```
INSERT INTO student_courses_1nf VALUES
(1, 'Rohit', 'Python', 'Amit', 15000),
(1, 'Rohit', 'SQL', 'Neha', 15000),
(2, 'Priya', 'Python', 'Amit', 18000),
(2, 'Priya', 'Excel', 'Karan', 18000),
(3, 'Rahul', 'SQL', 'Neha', 8000),
(4, 'Sneha', 'Excel', 'Karan', 16000),
(4, 'Sneha', 'Power BI', 'Pooja', 16000);
```

Check:

```
SELECT * FROM student_courses_1nf;
```

| Student ID | Student Name | Course   | Teacher | Fees  |
| ---------- | ------------ | -------- | ------- | ----- |
| 1          | Rohit        | Python   | Amit    | 15000 |
| 1          | Rohit        | SQL      | Neha    | 15000 |
| 2          | Priya        | Python   | Amit    | 18000 |
| 2          | Priya        | Excel    | Karan   | 18000 |
| 3          | Rahul        | SQL      | Neha    | 8000  |
| 4          | Sneha        | Excel    | Karan   | 16000 |
| 4          | Sneha        | Power BI | Pooja   | 16000 |

1NF achieved

Every cell now contains a single value.

### **Important Concept: Composite Primary Key**

Notice that we used:

```
PRIMARY KEY (student_id, course_name)
```

Why?

Because one student can study multiple courses.

- `student_id` alone is not unique.
- `course_name` alone is not unique.
- Together, they uniquely identify a student-course record.

This is called a **Composite Primary Key**.

# **4. Second Normal Form (2NF)**

## **What is 2NF?**

A table is in Second Normal Form when:

1. It satisfies 1NF.
2. Every non-key column depends on the whole candidate key, not just part of a composite candidate key.

This rule is called removing **Partial Dependency**.

### **Understand the Problem**

Our 1NF table:

| Student ID | Course | Student Name | Teacher | Fees  |
| ---------- | ------ | ------------ | ------- | ----- |
| 1          | Python | Rohit        | Amit    | 15000 |
| 1          | SQL    | Rohit        | Neha    | 15000 |
| 2          | Python | Priya        | Amit    | 18000 |
| 2          | Excel  | Priya        | Karan   | 18000 |

Primary Key: `(student_id, course_name)`

But observe:

- Student Name depends only on Student ID.
- Fees depends only on Student ID.
- Teacher depends on Course.
- The student-course relationship depends on both Student ID and Course.

This means some columns depend on only part of the composite key.

That is Partial Dependency.

### **Solution: Divide into Three Tables**

**Table 1: Students**

```
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(50),
    fees DECIMAL(10,2)
);
```

Insert data:

```
INSERT INTO students VALUES
(1, 'Rohit', 15000),
(2, 'Priya', 18000),
(3, 'Rahul', 8000),
(4, 'Sneha', 16000);
```

**Table 2: Courses**

```
CREATE TABLE courses (
    course_id INT PRIMARY KEY,
    course_name VARCHAR(50),
    teacher_name VARCHAR(50)
);
```

Insert data:

```
INSERT INTO courses VALUES
(101, 'Python', 'Amit'),
(102, 'SQL', 'Neha'),
(103, 'Excel', 'Karan'),
(104, 'Power BI', 'Pooja');
```

**Table 3: Student Course Mapping**

```
CREATE TABLE student_course_mapping (
    student_id INT,
    course_id INT,

    PRIMARY KEY (student_id, course_id),

    FOREIGN KEY (student_id)
        REFERENCES students(student_id),

    FOREIGN KEY (course_id)
        REFERENCES courses(course_id)
);
```

Insert data:

```
INSERT INTO student_course_mapping VALUES
(1, 101),
(1, 102),
(2, 101),
(2, 103),
(3, 102),
(4, 103),
(4, 104);
```

### **View the Normalized Data**

Students:

```
SELECT * FROM students;
```

| Student ID | Student Name | Fees  |
| ---------- | ------------ | ----- |
| 1          | Rohit        | 15000 |
| 2          | Priya        | 18000 |
| 3          | Rahul        | 8000  |
| 4          | Sneha        | 16000 |

Courses:

```
SELECT * FROM courses;
```

| Course ID | Course Name | Teacher |
| --------- | ----------- | ------- |
| 101       | Python      | Amit    |
| 102       | SQL         | Neha    |
| 103       | Excel       | Karan   |
| 104       | Power BI    | Pooja   |

Student Course Mapping:

```
SELECT * FROM student_course_mapping;
```

| Student ID | Course ID |
| ---------- | --------- |
| 1          | 101       |
| 1          | 102       |
| 2          | 101       |
| 2          | 103       |
| 3          | 102       |
| 4          | 103       |
| 4          | 104       |

2NF achieved

Now student information and course information are stored separately.

# **5. Third Normal Form (3NF)**

## **What is 3NF?**

A table is in Third Normal Form when:

1. It satisfies 2NF.
2. Non-key attributes must not depend on other non-key attributes.

This rule removes **Transitive Dependency**.

### **Understand the Problem**

Suppose we create a department table:

| Employee ID | Employee Name | Department ID | Department Name | Department Location |
| ----------- | ------------- | ------------- | --------------- | ------------------- |
| 101         | Rohit         | 1             | IT              | Mumbai              |
| 102         | Amit          | 2             | HR              | Pune                |
| 103         | Priya         | 1             | IT              | Mumbai              |
| 104         | Neha          | 3             | Sales           | Delhi               |

Here:

- Employee ID determines Department ID.
- Department ID determines Department Name.
- Department ID determines Department Location.

So Department Name and Department Location depend on Department ID, not directly on Employee ID.

This is a Transitive Dependency.

### **Solution: Divide into Two Tables**

**Table 1: Employees**

```
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50),
    department_id INT
);
```

Insert data:

```
INSERT INTO employees VALUES
(101, 'Rohit', 1),
(102, 'Amit', 2),
(103, 'Priya', 1),
(104, 'Neha', 3);
```

**Table 2: Departments**

```
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(50),
    department_location VARCHAR(50)
);
```

Insert data:

```
INSERT INTO departments VALUES
(1, 'IT', 'Mumbai'),
(2, 'HR', 'Pune'),
(3, 'Sales', 'Delhi');
```

3NF achieved

Department information is now stored only once.

### **Retrieve Complete Data Using JOIN**

Although we have divided data into different tables, we can combine it whenever required.

```
SELECT
    e.employee_id,
    e.employee_name,
    d.department_name,
    d.department_location
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id;
```

Expected output:

| Employee ID | Employee Name | Department | Location |
| ----------- | ------------- | ---------- | -------- |
| 101         | Rohit         | IT         | Mumbai   |
| 102         | Amit          | HR         | Pune     |
| 103         | Priya         | IT         | Mumbai   |
| 104         | Neha          | Sales      | Delhi    |

# **6. Difference Between 1NF, 2NF and 3NF**

| Normal Form | Main Rule                | Problem Removed                                    |
| ----------- | ------------------------ | -------------------------------------------------- |
| 1NF         | One value per cell       | Multiple values in a cell                          |
| 2NF         | No partial dependency    | Dependency on part of a composite key              |
| 3NF         | No transitive dependency | Non-key column depending on another non-key column |

## **7. Understand Functional Dependency**

Functional dependency means one column determines another column.

For example:

```
student_id → student_name
```

It means `student_id` determines `student_name`.

Another example:

```
department_id → department_name
```

It means each department ID identifies its department name.

Three important concepts:

| Concept               | Meaning                                   | Example                                       |
| --------------------- | ----------------------------------------- | --------------------------------------------- |
| Full Dependency       | Depends on the entire composite key       | Student ID + Course ID → Marks                |
| Partial Dependency    | Depends on part of a composite key        | Student ID → Student Name                     |
| Transitive Dependency | Depends through another non-key attribute | Employee ID → Department ID → Department Name |

# **8. Database Anomalies**

Normalization helps prevent three common database problems.

### **1. Insertion Anomaly**

Difficulty inserting data because some unrelated data is missing.

Example: You want to add a new course named Java, but no student has enrolled yet. In a poorly designed combined table, you may be unable to store the course independently.

### **2. Update Anomaly**

The same information must be updated in multiple rows.

Example: If the Python teacher changes from Amit to Rahul, you must update every Python record in the original table.

### **3. Deletion Anomaly**

Deleting one record accidentally removes other useful information.

Example: If the only student enrolled in Power BI leaves, deleting that student's row could also remove the only stored record of the Power BI course.

# **9. Normalization Flow**

**UNF – Unnormalized Form**

Multiple values in cells and repeating groups

Remove repeating groups

**1NF – First Normal Form**

Atomic values in every cell

Remove partial dependencies

**2NF – Second Normal Form**

Every non-key attribute depends on the whole candidate key

Remove transitive dependencies

**3NF – Third Normal Form**

No transitive dependency of non-key attributes

# **10. Practice Questions for Students**

Use the `normalization_db` database.

**Question 1:** Create a table containing Student ID, Student Name and three subject columns. Explain why it violates 1NF.

**Question 2:** Convert the following table into 1NF.

| Student ID | Student Name | Subjects        |
| ---------- | ------------ | --------------- |
| 1          | Rohit        | SQL, Python     |
| 2          | Priya        | Excel, Power BI |
| 3          | Amit         | SQL, Excel      |

**Question 3:** Identify partial dependency in a table having `(student_id, course_id)` as its composite primary key.

**Question 4:** Explain why department details should be stored separately from employee details.

**Question 5:** Identify the transitive dependency:

```
employee_id → department_id
department_id → department_name
```

**Question 6:** Create Students, Courses and Student_Course tables using Primary Keys and Foreign Keys.

**Question 7:** Retrieve student names and their course names using JOIN.

# **11. Interview Questions**

1. What is database normalization?
2. Why do we use normalization?
3. What is the difference between 1NF, 2NF and 3NF?
4. What is a composite primary key?
5. What is partial dependency?
6. What is transitive dependency?
7. What is functional dependency?
8. What are insertion, update and deletion anomalies?
9. Can a table be in 2NF but not in 3NF?
10. What is the difference between normalization and denormalization?

## **Final Revision**

- **1NF:** One value in each cell.
- **2NF:** Remove partial dependency.
- **3NF:** Remove transitive dependency.
- **Normalization:** Reduce duplication and improve data consistency.
- **JOIN:** Combine normalized tables when you need to retrieve related information.

**Teaching sequence:** First demonstrate the unnormalized student table, then convert it into 1NF, 2NF and 3NF step by step. Ask students to identify which columns depend on which keys before splitting each table. This makes normalization much easier to understand.
