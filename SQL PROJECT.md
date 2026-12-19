# **SQL Mega Project – Retail Business Management & Analytics**

**Project Type:** Single Comprehensive SQL Project\
**Database:** `retail_mega_project`\
**SQL Version:** MySQL 8.0+

# **PART A – STUDENT COPY**

## **1. Project Scenario**

A retail company operates multiple stores across India. It sells products from different categories through online and offline channels.

The company wants to analyse:

- Customer registration and purchasing behaviour.
- Product and category performance.
- Store-wise and employee-wise sales.
- Monthly and yearly revenue.
- Payment methods and payment status.
- Product returns and refund amounts.
- Top-performing customers and products.
- Employee and department performance.

Students must use SQL to manage the database and solve the business problems.

## **2. Database Schema**

Database name: `retail_mega_project`

The database contains 10 tables.

**Database relationship overview**

**customers**

customer_id (PK)

**orders**

order_id (PK), customer_id (FK), store_id (FK), employee_id (FK)

**order_items**

order_item_id (PK), order_id (FK), product_id (FK)

**payments**

payment_id (PK), order_id (FK)

**returns**

return_id (PK), order_id (FK), product_id (FK)

**products**

product_id (PK), category_id (FK)

**categories**

category_id (PK)

**stores**

store_id (PK)

**employees**

employee_id (PK), department_id (FK), store_id (FK), manager_id (self-reference)

**departments**

department_id (PK)

PK = Primary Key | FK = Foreign Key. This is a simplified relationship overview; the table definitions below specify the exact relationships.

## **3. Table Structures**

### **Table 1: customers**

| Column Name       | Data Type    | Description       |
| ----------------- | ------------ | ----------------- |
| customer_id       | INT          | Primary Key       |
| customer_name     | VARCHAR(100) | Customer name     |
| gender            | VARCHAR(10)  | Gender            |
| city              | VARCHAR(50)  | City              |
| state             | VARCHAR(50)  | State             |
| registration_date | DATE         | Registration date |

### **Table 2: categories**

| Column Name   | Data Type   | Description   |
| ------------- | ----------- | ------------- |
| category_id   | INT         | Primary Key   |
| category_name | VARCHAR(50) | Category name |

### **Table 3: products**

| Column Name   | Data Type     | Description   |
| ------------- | ------------- | ------------- |
| product_id    | INT           | Primary Key   |
| product_name  | VARCHAR(100)  | Product name  |
| category_id   | INT           | Foreign Key   |
| cost_price    | DECIMAL(10,2) | Purchase cost |
| selling_price | DECIMAL(10,2) | Selling price |

### **Table 4: stores**

| Column Name | Data Type    | Description |
| ----------- | ------------ | ----------- |
| store_id    | INT          | Primary Key |
| store_name  | VARCHAR(100) | Store name  |
| city        | VARCHAR(50)  | City        |
| state       | VARCHAR(50)  | State       |

### **Table 5: departments**

| Column Name     | Data Type   | Description     |
| --------------- | ----------- | --------------- |
| department_id   | INT         | Primary Key     |
| department_name | VARCHAR(50) | Department name |

### **Table 6: employees**

| Column Name   | Data Type    | Description                  |
| ------------- | ------------ | ---------------------------- |
| employee_id   | INT          | Primary Key                  |
| employee_name | VARCHAR(100) | Employee name                |
| department_id | INT          | Foreign Key                  |
| store_id      | INT          | Foreign Key                  |
| manager_id    | INT          | Self-referencing Foreign Key |
| joining_date  | DATE         | Joining date                 |

### **Table 7: orders**

| Column Name   | Data Type   | Description   |
| ------------- | ----------- | ------------- |
| order_id      | INT         | Primary Key   |
| customer_id   | INT         | Foreign Key   |
| store_id      | INT         | Foreign Key   |
| employee_id   | INT         | Foreign Key   |
| order_date    | DATE        | Order date    |
| order_status  | VARCHAR(30) | Order status  |
| sales_channel | VARCHAR(30) | Sales channel |

### **Table 8: order_items**

| Column Name      | Data Type     | Description            |
| ---------------- | ------------- | ---------------------- |
| order_item_id    | INT           | Primary Key            |
| order_id         | INT           | Foreign Key            |
| product_id       | INT           | Foreign Key            |
| quantity         | INT           | Quantity sold          |
| unit_price       | DECIMAL(10,2) | Selling price per unit |
| discount_percent | DECIMAL(5,2)  | Discount percentage    |

### **Table 9: payments**

| Column Name    | Data Type     | Description    |
| -------------- | ------------- | -------------- |
| payment_id     | INT           | Primary Key    |
| order_id       | INT           | Foreign Key    |
| payment_date   | DATE          | Payment date   |
| payment_method | VARCHAR(30)   | Payment method |
| payment_amount | DECIMAL(12,2) | Payment amount |
| payment_status | VARCHAR(30)   | Payment status |

### **Table 10: returns**

| Column Name     | Data Type     | Description       |
| --------------- | ------------- | ----------------- |
| return_id       | INT           | Primary Key       |
| order_id        | INT           | Foreign Key       |
| product_id      | INT           | Foreign Key       |
| return_date     | DATE          | Return date       |
| return_quantity | INT           | Returned quantity |
| return_reason   | VARCHAR(100)  | Reason for return |
| refund_amount   | DECIMAL(12,2) | Refund amount     |

## **4. Dataset**

The following data is provided for students to enter into the database. It contains 10 related tables.

### **4.1 Customers**

| customer_id | customer_name | gender | city      | state       | registration_date |
| ----------- | ------------- | ------ | --------- | ----------- | ----------------- |
| 1           | Rohit         | Male   | Mumbai    | Maharashtra | 2025-01-05        |
| 2           | Priya         | Female | Pune      | Maharashtra | 2025-01-10        |
| 3           | Amit          | Male   | Delhi     | Delhi       | 2025-01-15        |
| 4           | Neha          | Female | Bangalore | Karnataka   | 2025-01-20        |
| 5           | Rahul         | Male   | Mumbai    | Maharashtra | 2025-02-05        |
| 6           | Sneha         | Female | Pune      | Maharashtra | 2025-02-10        |
| 7           | Vikas         | Male   | Delhi     | Delhi       | 2025-02-15        |
| 8           | Anjali        | Female | Bangalore | Karnataka   | 2025-02-20        |
| 9           | Karan         | Male   | Mumbai    | Maharashtra | 2025-03-01        |
| 10          | Pooja         | Female | Pune      | Maharashtra | 2025-03-05        |
| 11          | Meera         | Female | Delhi     | Delhi       | 2025-03-10        |
| 12          | Arjun         | Male   | Bangalore | Karnataka   | 2025-03-15        |

### **4.2 Categories**

| category_id | category_name   |
| ----------- | --------------- |
| 1           | Electronics     |
| 2           | Furniture       |
| 3           | Fashion         |
| 4           | Stationery      |
| 5           | Home Appliances |

### **4.3 Products**

| product_id | product_name    | category_id | cost_price | selling_price |
| ---------- | --------------- | ----------- | ---------- | ------------- |
| 101        | Laptop          | 1           | 35000      | 45000         |
| 102        | Mouse           | 1           | 300        | 500           |
| 103        | Keyboard        | 1           | 600        | 1000          |
| 104        | Monitor         | 1           | 7000       | 10000         |
| 105        | Office Chair    | 2           | 3000       | 4500          |
| 106        | Office Table    | 2           | 5000       | 7500          |
| 107        | Mens Shirt      | 3           | 500        | 900           |
| 108        | Womens Dress    | 3           | 800        | 1400          |
| 109        | Notebook        | 4           | 30         | 50            |
| 110        | Pen             | 4           | 5          | 10            |
| 111        | Washing Machine | 5           | 15000      | 20000         |
| 112        | Refrigerator    | 5           | 18000      | 25000         |

### **4.4 Stores**

| store_id | store_name           | city      | state       |
| -------- | -------------------- | --------- | ----------- |
| 1        | Mumbai Central Store | Mumbai    | Maharashtra |
| 2        | Pune City Store      | Pune      | Maharashtra |
| 3        | Delhi Main Store     | Delhi     | Delhi       |
| 4        | Bangalore Store      | Bangalore | Karnataka   |

### **4.5 Departments**

| department_id | department_name  |
| ------------- | ---------------- |
| 1             | Sales            |
| 2             | IT               |
| 3             | Finance          |
| 4             | Customer Support |
| 5             | Management       |

### **4.6 Employees**

| employee_id | employee_name | department_id | store_id | manager_id | joining_date |
| ----------- | ------------- | ------------- | -------- | ---------- | ------------ |
| 1           | Rajesh        | 5             | 1        | NULL       | 2020-01-10   |
| 2           | Rohit         | 1             | 1        | 1          | 2021-03-15   |
| 3           | Priya         | 1             | 2        | 1          | 2021-06-20   |
| 4           | Amit          | 2             | 1        | 1          | 2022-01-10   |
| 5           | Neha          | 3             | 2        | 1          | 2022-04-12   |
| 6           | Rahul         | 1             | 3        | 1          | 2022-08-15   |
| 7           | Sneha         | 4             | 4        | 1          | 2023-02-10   |
| 8           | Vikas         | 1             | 4        | 1          | 2023-05-15   |

### **4.7 Orders**

| order_id | customer_id | store_id | employee_id | order_date | order_status | sales_channel |
| -------- | ----------- | -------- | ----------- | ---------- | ------------ | ------------- |
| 1001     | 1           | 1        | 2           | 2025-01-05 | Delivered    | Store         |
| 1002     | 2           | 2        | 3           | 2025-01-08 | Delivered    | Online        |
| 1003     | 3           | 3        | 6           | 2025-01-12 | Delivered    | Store         |
| 1004     | 4           | 4        | 8           | 2025-01-15 | Cancelled    | Online        |
| 1005     | 5           | 1        | 2           | 2025-02-02 | Delivered    | Store         |
| 1006     | 6           | 2        | 3           | 2025-02-05 | Delivered    | Online        |
| 1007     | 7           | 3        | 6           | 2025-02-10 | Pending      | Store         |
| 1008     | 8           | 4        | 8           | 2025-02-15 | Delivered    | Online        |
| 1009     | 9           | 1        | 2           | 2025-03-01 | Delivered    | Store         |
| 1010     | 10          | 2        | 3           | 2025-03-05 | Delivered    | Online        |
| 1011     | 11          | 3        | 6           | 2025-03-10 | Delivered    | Store         |
| 1012     | 12          | 4        | 8           | 2025-03-15 | Cancelled    | Online        |
| 1013     | 1           | 1        | 2           | 2025-04-02 | Delivered    | Online        |
| 1014     | 2           | 2        | 3           | 2025-04-05 | Delivered    | Store         |
| 1015     | 3           | 3        | 6           | 2025-04-10 | Delivered    | Online        |
| 1016     | 4           | 4        | 8           | 2025-04-15 | Delivered    | Store         |
| 1017     | 5           | 1        | 2           | 2025-05-01 | Pending      | Online        |
| 1018     | 6           | 2        | 3           | 2025-05-05 | Delivered    | Store         |
| 1019     | 7           | 3        | 6           | 2025-06-01 | Delivered    | Online        |
| 1020     | 8           | 4        | 8           | 2025-06-05 | Delivered    | Store         |

### **4.8 Order Items**

| order_item_id | order_id | product_id | quantity | unit_price | discount_percent |
| ------------- | -------- | ---------- | -------- | ---------- | ---------------- |
| 1             | 1001     | 101        | 1        | 45000      | 5                |
| 2             | 1001     | 102        | 2        | 500        | 0                |
| 3             | 1002     | 103        | 1        | 1000       | 10               |
| 4             | 1002     | 109        | 5        | 50         | 0                |
| 5             | 1003     | 104        | 1        | 10000      | 5                |
| 6             | 1004     | 107        | 2        | 900        | 0                |
| 7             | 1005     | 105        | 2        | 4500       | 10               |
| 8             | 1005     | 106        | 1        | 7500       | 5                |
| 9             | 1006     | 108        | 2        | 1400       | 10               |
| 10            | 1006     | 110        | 10       | 10         | 0                |
| 11            | 1007     | 111        | 1        | 20000      | 0                |
| 12            | 1008     | 112        | 1        | 25000      | 5                |
| 13            | 1009     | 101        | 1        | 45000      | 0                |
| 14            | 1009     | 102        | 3        | 500        | 5                |
| 15            | 1010     | 103        | 2        | 1000       | 0                |
| 16            | 1010     | 109        | 10       | 50         | 0                |
| 17            | 1011     | 104        | 2        | 10000      | 10               |
| 18            | 1012     | 107        | 1        | 900        | 0                |
| 19            | 1013     | 105        | 1        | 4500       | 0                |
| 20            | 1013     | 106        | 2        | 7500       | 10               |
| 21            | 1014     | 108        | 1        | 1400       | 0                |
| 22            | 1014     | 110        | 20       | 10         | 0                |
| 23            | 1015     | 111        | 1        | 20000      | 5                |
| 24            | 1015     | 112        | 1        | 25000      | 10               |
| 25            | 1016     | 101        | 1        | 45000      | 5                |
| 26            | 1016     | 102        | 2        | 500        | 0                |
| 27            | 1017     | 103        | 1        | 1000       | 0                |
| 28            | 1018     | 105        | 3        | 4500       | 5                |
| 29            | 1018     | 106        | 1        | 7500       | 0                |
| 30            | 1019     | 107        | 3        | 900        | 10               |
| 31            | 1019     | 108        | 2        | 1400       | 5                |
| 32            | 1020     | 109        | 20       | 50         | 0                |
| 33            | 1020     | 110        | 50       | 10         | 0                |
| 34            | 1020     | 111        | 1        | 20000      | 0                |
| 35            | 1020     | 112        | 1        | 25000      | 0                |

### **4.9 Payments**

| payment_id | order_id | payment_date | payment_method | payment_amount | payment_status |
| ---------- | -------- | ------------ | -------------- | -------------- | -------------- |
| 1          | 1001     | 2025-01-05   | UPI            | 44000          | Completed      |
| 2          | 1002     | 2025-01-08   | Card           | 1200           | Completed      |
| 3          | 1003     | 2025-01-12   | Cash           | 9500           | Completed      |
| 4          | 1004     | 2025-01-15   | UPI            | 1800           | Failed         |
| 5          | 1005     | 2025-02-02   | Card           | 16000          | Completed      |
| 6          | 1006     | 2025-02-05   | UPI            | 3500           | Completed      |
| 7          | 1007     | 2025-02-10   | Cash           | 20000          | Pending        |
| 8          | 1008     | 2025-02-15   | Card           | 23750          | Completed      |
| 9          | 1009     | 2025-03-01   | UPI            | 45500          | Completed      |
| 10         | 1010     | 2025-03-05   | Cash           | 2500           | Completed      |
| 11         | 1011     | 2025-03-10   | Card           | 18000          | Completed      |
| 12         | 1012     | 2025-03-15   | UPI            | 900            | Failed         |
| 13         | 1013     | 2025-04-02   | UPI            | 18000          | Completed      |
| 14         | 1014     | 2025-04-05   | Cash           | 1600           | Completed      |
| 15         | 1015     | 2025-04-10   | Card           | 40500          | Completed      |
| 16         | 1016     | 2025-04-15   | UPI            | 44000          | Completed      |
| 17         | 1017     | 2025-05-01   | Card           | 1000           | Pending        |
| 18         | 1018     | 2025-05-05   | UPI            | 20500          | Completed      |
| 19         | 1019     | 2025-06-01   | Cash           | 5000           | Completed      |
| 20         | 1020     | 2025-06-05   | Card           | 45000          | Completed      |

### **4.10 Returns**

| return_id | order_id | product_id | return_date | return_quantity | return_reason | refund_amount |
| --------- | -------- | ---------- | ----------- | --------------- | ------------- | ------------- |
| 1         | 1001     | 102        | 2025-01-10  | 1               | Damaged       | 500           |
| 2         | 1005     | 105        | 2025-02-08  | 1               | Quality Issue | 4500          |
| 3         | 1008     | 112        | 2025-02-20  | 1               | Wrong Product | 25000         |
| 4         | 1011     | 104        | 2025-03-15  | 1               | Damaged       | 10000         |
| 5         | 1018     | 105        | 2025-05-10  | 1               | Size Issue    | 4500          |

# **5. Student Assignment – 70 Questions**

**Instructions:** Solve all questions using the provided database and tables. Do not use manually calculated answers. Write queries and verify the results.

## **Module 1: Database Fundamentals and SQL Commands**

1. Create a database named `retail_mega_project`.
2. Identify the primary key and foreign key in all 10 tables.
3. Display the structure of the customers table.
4. Add a new column `email` to the customers table.
5. Insert a new customer with your own sample details.
6. Update the city of the newly inserted customer.
7. Delete the newly inserted customer.

## **Module 2: Basic Querying**

8. Display all customers.
9. Display only customer name, city and state.
10. Find customers who belong to Mumbai.
11. Find products with a selling price greater than ₹5,000.
12. Display all unique cities from the customers table.
13. Find orders placed between January and March 2025.
14. Display all orders in descending order of order date.

## **Module 3: Aggregate Functions**

15. Find the total number of customers.
16. Find the average selling price of all products.
17. Find the minimum and maximum product selling price.
18. Calculate the total quantity sold for each product.
19. Find total revenue generated by each order.
20. Find total sales generated by each month.

## **Module 4: Relationships and JOINs**

21. Display customer names along with their order IDs.
22. Display order IDs along with customer names and order dates.
23. Display product names along with their category names.
24. Display employee names along with their department names.
25. Display order IDs, customer names and store names.
26. Display all customers, including customers who have never placed an order.
27. Display employees along with their manager names.

## **Module 5: Business Analysis**

28. Calculate the total order value after discount.
29. Find total revenue generated by each store.
30. Find the top 5 customers based on total purchase value.
31. Find the top 5 products based on total sales quantity.
32. Calculate total sales for each sales channel.
33. Find the most frequently used payment method.
34. Find the number of orders for each order status.
35. Find customers who have placed more than one order.
36. Calculate the return quantity and refund amount for each product.
37. Find products that have never been ordered.
38. Calculate the profit generated by each product using its cost price and selling price.

## **Module 6: Advanced SQL**

39. Find products whose selling price is greater than the average selling price.
40. Find customers who have placed orders with a value greater than ₹20,000.
41. Find the highest-revenue product in each category.
42. Find the second-highest product based on total revenue.
43. Find the top 3 customers based on total purchase value.
44. Calculate monthly revenue using a Common Table Expression (CTE).
45. Categorize orders into High, Medium and Low value orders.
46. Find customers who have at least one delivered order using EXISTS.
47. Display a combined list of customer cities and store cities using UNION.
48. Display a combined list of customer cities and store cities using UNION ALL.

## **Module 7: SQL Analytics and Window Functions**

49. Assign a unique row number to products based on selling price.
50. Rank products based on selling price using RANK().
51. Rank products based on selling price using DENSE_RANK().
52. Calculate a running total of monthly revenue.
53. Compare the current month's revenue with the previous month's revenue using LAG().
54. Calculate a three-month moving average of revenue.
55. Calculate each product's percentage contribution to total revenue.
56. Find the top 2 products by revenue in each category.

## **Module 8: Database Programming**

57. Create a view to display order details with customer and store information.
58. Create a view to display product-wise revenue.
59. Create a stored procedure to display all orders for a given customer ID.
60. Create a stored procedure to display employees belonging to a particular department.
61. Create a user-defined function to calculate the discounted value of an order item.
62. Create a trigger to maintain a product price change audit record whenever a product selling price is updated.

## **Module 9: Database Architecture and Performance**

63. Create an index on the order date column.
64. Create a composite index on order status and order date.
65. Display all indexes created on the orders table.
66. Start a transaction, update a product selling price and undo the change using ROLLBACK.
67. Start a transaction, update a product selling price and permanently save the change using COMMIT.
68. Explain the difference between primary keys and foreign keys with examples from this project.
69. Explain how normalization is applied in this database.
70. Identify one suitable table structure for maintaining historical product price changes.

# **6. Student Submission Requirements**

Students must submit:

1. Database and all 10 tables.
2. Complete dataset entered into the tables.
3. SQL queries for all 70 questions.
4. Output screenshots for every question.
5. View, stored procedure, function and trigger demonstrations.
6. Transaction demonstrations using COMMIT and ROLLBACK.
7. A short explanation of the database relationships.

## **Suggested Evaluation – 100 Marks**

| Section                                   | Marks   |
| ----------------------------------------- | ------- |
| Database and table creation               | 10      |
| Dataset entry and relationships           | 10      |
| Basic SQL queries                         | 15      |
| Aggregate functions and JOINs             | 15      |
| Business analysis                         | 15      |
| Advanced SQL and CTE                      | 10      |
| Window functions                          | 10      |
| Views, procedures, functions and triggers | 10      |
| Transactions and database concepts        | 5       |
| **Total**                                 | **100** |


<!--

# **PART B – TEACHER COPY**

Teacher only – do not distribute to students

This section contains the answer key and SQL implementation topics. Keep it separate from the student handout.

**Teacher's solution coverage:**

| Question | Teacher solution topic                                           |
| -------- | ---------------------------------------------------------------- |
| Q1–Q7    | CREATE DATABASE, DESCRIBE, ALTER, INSERT, UPDATE, DELETE         |
| Q8–Q14   | SELECT, WHERE, DISTINCT, BETWEEN, ORDER BY                       |
| Q15–Q20  | COUNT, AVG, MIN, MAX, SUM, GROUP BY                              |
| Q21–Q27  | INNER JOIN, LEFT JOIN, SELF JOIN                                 |
| Q28–Q38  | Discount calculation, revenue, profit, returns, ranking          |
| Q39–Q48  | Subqueries, CTE, CASE, EXISTS, UNION, UNION ALL                  |
| Q49–Q56  | ROW_NUMBER, RANK, DENSE_RANK, running total, LAG, moving average |
| Q57–Q62  | CREATE VIEW, PROCEDURE, FUNCTION, TRIGGER                        |
| Q63–Q65  | CREATE INDEX, composite index, SHOW INDEX                        |
| Q66–Q67  | START TRANSACTION, ROLLBACK, COMMIT                              |
| Q68–Q70  | Keys, normalization, historical data design                      |

**Important teacher checks before distributing:**

- The dataset has 12 customers, 5 categories, 12 products, 4 stores, 5 departments, 8 employees, 20 orders, 35 order items, 20 payments and 5 returns.
- The `returns` table should ideally reference `order_item_id`, not only `order_id` and `product_id`, to identify the exact purchased item being returned. For this teaching dataset, the simpler relationship is retained.
- Payment amounts are sample payment records and should not be assumed to reconcile exactly with order item totals.
- For revenue questions, define revenue consistently as the discounted value of delivered order items. Do not count cancelled or pending orders as completed sales.
- For Q54, explain that a three-row moving average is not necessarily three consecutive calendar months if a month has no delivered sales.
- For Q41, use `RANK()` instead of `ROW_NUMBER()` if all products tied for the highest category revenue should be returned.

**Topic verification:** The project covers the requested SQL syllabus from database fundamentals through indexes and normalization. OLTP and OLAP have been excluded, and no SQL answer code appears in the student copy above.
-->
