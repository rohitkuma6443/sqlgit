# **OLTP, OLAP and Data Warehouse in SQL**

These three concepts are important in database management and data analytics. Let's understand them with simple definitions, real-world examples, and a common MySQL database.

## **1. OLTP (Online Transaction Processing)**

**Definition:** OLTP is a database system used to manage day-to-day business transactions.

It handles frequent operations such as:

- INSERT – Adding new records.
- UPDATE – Updating existing records.
- DELETE – Removing records.
- SELECT – Retrieving records.

**Real-world examples:**

- Online shopping orders.
- ATM transactions.
- Railway ticket booking.
- Banking transactions.
- Hospital patient registration.

### **Example: Online Shopping Database**

Suppose we have an online shopping company.

**Database:** `shop_db`

**Table: Customers**

| CustomerID | CustomerName | City   |
| ---------- | ------------ | ------ |
| 1          | Rohit        | Mumbai |
| 2          | Amit         | Pune   |
| 3          | Priya        | Delhi  |

**Table: Orders**

| OrderID | CustomerID | Amount | Status    |
| ------- | ---------- | ------ | --------- |
| 101     | 1          | 2500   | Completed |
| 102     | 2          | 1500   | Pending   |
| 103     | 3          | 3500   | Completed |

**OLTP SQL Examples**

Insert a new order:

```
INSERT INTO Orders
VALUES (104, 1, 4500, 'Pending');
```

Update order status:

```
UPDATE Orders
SET Status = 'Completed'
WHERE OrderID = 102;
```

Retrieve customer orders:

```
SELECT *
FROM Orders
WHERE CustomerID = 1;
```

**Main purpose:** To process business transactions quickly and accurately.

## **2. OLAP (Online Analytical Processing)**

**Definition:** OLAP is a system used to analyze large amounts of historical business data and generate reports for decision-making.

It helps businesses answer questions such as:

- What were total sales this year?
- Which product generated the highest revenue?
- Which city has the highest sales?
- What is the monthly sales growth?
- Which customers purchase the most?

**Real-world examples:**

- Sales analysis.
- Financial reporting.
- Business intelligence.
- Customer behavior analysis.
- Monthly and yearly performance reports.

### **Example: Sales Analysis**

Suppose management wants to calculate total sales city-wise.

```
SELECT
    c.City,
    SUM(o.Amount) AS TotalSales
FROM Customers c
JOIN Orders o
    ON c.CustomerID = o.CustomerID
GROUP BY c.City;
```

Another example: Find total sales by order status.

```
SELECT
    Status,
    SUM(Amount) AS TotalSales
FROM Orders
GROUP BY Status;
```

**Main purpose:** To analyze data and support business decisions.

## **3. Data Warehouse**

**Definition:** A Data Warehouse is a centralized storage system that collects and stores historical data from multiple sources for reporting and analysis.

A company may collect data from:

- MySQL database
- Excel files
- CRM software
- ERP software
- Website
- Sales applications

All this data can be integrated into a Data Warehouse.

### **Example: Company Data Warehouse**

Suppose an organization has three departments.

**Data Sources**

**Sales**

Orders

**CRM**

Customers

**Finance**

Payments

ETL / ELT Process

Extract, Transform and Load

**DATA WAREHOUSE**

Centralized Historical Data

**Power BI**

Dashboards

**Reports**

Business Analysis

### **Why do companies need a Data Warehouse?**

Imagine a company has been operating for 10 years.

It has millions of sales records, customer records and financial transactions.

Instead of running heavy analytical queries on its live business database, the company can move integrated historical data into a Data Warehouse.

Benefits:

1. Stores historical data.
2. Combines data from multiple sources.
3. Supports complex analytical queries.
4. Improves reporting performance.
5. Helps management make better decisions.

## **4. Difference Between OLTP, OLAP and Data Warehouse**

| Feature    | OLTP                           | OLAP                           | Data Warehouse             |
| ---------- | ------------------------------ | ------------------------------ | -------------------------- |
| Full Form  | Online Transaction Processing  | Online Analytical Processing   | No full form               |
| Purpose    | Daily transactions             | Data analysis                  | Centralized data storage   |
| Data       | Current operational data       | Historical and aggregated data | Integrated historical data |
| Operations | INSERT, UPDATE, DELETE         | Complex SELECT queries         | Data loading and querying  |
| Users      | Cashiers, employees, customers | Analysts, managers             | Analysts, BI teams         |
| Example    | Order placement                | Sales analysis                 | Central sales database     |

## **5. Important Concepts to Understand**

| Concept          | Meaning                                                                |
| ---------------- | ---------------------------------------------------------------------- |
| ETL              | Extract, Transform, Load                                               |
| ELT              | Extract, Load, Transform                                               |
| Fact Table       | Stores measurable business data, such as sales and quantity            |
| Dimension Table  | Stores descriptive information, such as customer, product and location |
| Star Schema      | One fact table connected to multiple dimension tables                  |
| Snowflake Schema | Dimension tables are further divided into related tables               |
| Historical Data  | Data collected and maintained over time                                |

### **Example: Star Schema**

[Star vs Snowflake vs Wide Table vs SCD: A Practical Guide for Data Engineers | by Tejprakash | Medium](https://images.openai.com/static-rsc-4/ZfjaOUiRBxWwruBIK-2c_6B2XXAVVc1yA4UInU0Z40o-nggvw9Lfo7MftCf8Y_LeD4dAq7FE65PCsBGb1qQ6QZ1QrE8hj-hwtaHWN08TXx218KEn9fT2QDXWxZm6G7zlXq3YvXcRisIPspr85GwVhmyTIew2vsrZPRet4imxRyA?purpose=inline)

[medium.com](https://medium.com/%40tejprakashbk1996/star-vs-snowflake-vs-wide-table-vs-scd-a-practical-guide-for-data-engineers-5030624a48bb?utm_source=chatgpt.com)

A typical sales Data Warehouse may contain:

- Fact_Sales
- Dim_Customer
- Dim_Product
- Dim_Date
- Dim_Location

## **6. Practical Understanding: How They Work Together**

Consider Amazon as an example.

1. A customer places an order. The transaction is processed using an OLTP system.
2. Order information is extracted and loaded into a Data Warehouse.
3. OLAP queries analyze sales, customers, products and revenue.
4. Power BI displays the analytical results through dashboards.

**Remember:**

- OLTP = Process transactions.
- Data Warehouse = Store integrated historical data.
- OLAP = Analyze data.

## **7. Practice Questions for Students**

1. What is OLTP? Give three real-world examples.
2. What is OLAP?
3. What is the difference between OLTP and OLAP?
4. Why do companies use Data Warehouses?
5. What is ETL?
6. What is the difference between ETL and ELT?
7. What is a Fact Table?
8. What is a Dimension Table?
9. What is Star Schema?
10. Why should analytical queries sometimes run separately from operational databases?

## **8. Interview Questions**

1. Can OLTP and OLAP work together?
2. Why is OLTP optimized for INSERT and UPDATE operations?
3. Why is historical data important in a Data Warehouse?
4. What is the difference between a database and a Data Warehouse?
5. What is the difference between a Fact Table and a Dimension Table?

**Recommended learning sequence for Data Analyst students:**

1. OLTP – Understand transactional databases.
2. OLAP – Understand analytical processing.
3. Data Warehouse – Understand centralized data storage.
4. ETL and ELT – Learn data integration.
5. Fact and Dimension Tables – Learn dimensional modeling.
6. Star and Snowflake Schema – Learn Data Warehouse design.

This sequence will also prepare students for Microsoft Fabric and Power BI.
