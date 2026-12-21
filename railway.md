# **How to Deploy Only a MySQL Database on Railway**

If you want to use **only MySQL and Railway**, you do not need Python, Java, PHP, Node.js or GitHub.

You can directly deploy a MySQL database on Railway and access it using MySQL Workbench.

## **Step 1: Create a MySQL database on Railway**

[Complete Guide to Developing and Deploying a React Spring Boot MySQL Boilerplate | by viraj sameera | Medium](https://images.openai.com/static-rsc-4/7D3HyiZvfsGlroclrhvMJDpn0wB-dNnd8tyCPv0njHe7YPDNwqBebjzDUQ-iYyfDFNQ2UthsR8CbaeDonZfumoiR-ZGDgoKRRnEPEaGBVp8oKxEtDc3mWvwayhrMJdtIEhgd38xf9-Rel8pdh3vZYaTpWiqRLb4GdmBQa5-sYDk?purpose=inline)

[medium.com](https://medium.com/%40virajofficial/complete-guide-to-developing-and-deploying-a-react-spring-boot-mysql-boilerplate-6461765fe744?utm_source=chatgpt.com)

1. Visit [Railway](https://railway.com/?utm_source=chatgpt.com).
2. Login to your account.
3. Click **New Project**.
4. Select **Database**.
5. Select **MySQL**.
6. Wait until the database deployment is successful.

Your MySQL database is now hosted in the cloud.

## **Step 2: Get MySQL connection details**

[\[Railway\] Railway로 스프링 프로젝트 무료 배포하기 (MySQL 연동까지) — 삥구의 개발블로그](https://images.openai.com/static-rsc-4/WKGm126neWEsZCStGpkX6aS648s_EAI1lMWqY7-jN8OXZnVgpSLb9QzJoJYMI8u2Dg4QWvr8HkDtSPZH7U8xH4EJiNo1r4TEs6VDTheNgaBchY9gzCgxLq8uzq2LeTBLUmUyJGSQeHa_95Wt4pHWlcP2l11XviAXTv0_cPyc0V0?purpose=inline)

[bbin-guuuu.tistory.com](https://bbin-guuuu.tistory.com/19?utm_source=chatgpt.com)

1. Click your MySQL service.
2. Open **Variables**.
3. Note these five details:

| Variable | Example (illustrative) |
| -------- | ---------------------- |
| Host     | Your Railway host      |
| Port     | Your Railway port      |
| Username | Your MySQL username    |
| Password | Your MySQL password    |
| Database | Your database name     |

Do not use the example values. Copy your actual Railway credentials.

## **Step 3: Enable external connection**

To connect from your computer:

1. Open MySQL service.
2. Go to **Settings → Networking**.
3. Select **Public Networking / TCP Proxy**.
4. Enable public access.

Railway will generate a public TCP connection address and populate `MYSQL_PUBLIC_URL`.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.railway.com\&sz=32)

Railway Docs



## **Step 4: Connect using MySQL Workbench**

[MySQL :: MySQL Workbench Manual :: 5.2 Creating A New MySQL Connection (Tutorial)](https://images.openai.com/static-rsc-4/q_vsuoDFvQ4PBKidM-7NFyHKTgYJvd9igSNNscu6hNKpRspBqVNSX0uaxlhPIDQZG1LUvbU79nPqUXBSaduWp4AucKCI9o2OaXHM7-DwQq8rRFoiljN66KgnKFDF72qmK40HveuM-mhviXZMpedcTGBoRRxAz0eXH1zu5qZfRKo?purpose=inline)

[dev.mysql.com](https://dev.mysql.com/doc/workbench/en/wb-getting-started-tutorial-create-connection.html?utm_source=chatgpt.com)

Open MySQL Workbench:

1. Click the `+` icon beside MySQL Connections.
2. Enter the following:

| Workbench field | Railway value          |
| --------------- | ---------------------- |
| Connection Name | Railway MySQL          |
| Hostname        | Railway public host    |
| Port            | Railway public port    |
| Username        | Railway MySQL username |
| Password        | Railway MySQL password |

3. Click **Test Connection**.
4. If successful, click OK.

## **Step 5: Perform a practical SQL project**

Now execute these queries in MySQL Workbench.

**Create a database**

```
CREATE DATABASE company_db;
USE company_db;
```

**Create an employee table**

```
CREATE TABLE employees (
    emp_id INT PRIMARY KEY AUTO_INCREMENT,
    emp_name VARCHAR(100),
    department VARCHAR(50),
    salary DECIMAL(10,2)
);
```

**Insert records**

```
INSERT INTO employees
(emp_name, department, salary)
VALUES
('Rahul', 'IT', 35000),
('Priya', 'HR', 30000),
('Amit', 'Finance', 40000);
```

**Fetch records**

```
SELECT * FROM employees;
```

[How to Create a Database, Table, and Perform Basic SQL Queries in MySQL | by P N praveen | Medium](https://images.openai.com/static-rsc-4/wFNkOMaPQ7KX9SQPUnBqgCnNxG5eo47hpb-QXAmN2U29Cmq-lh74cWqyCuSi0PRdJw3iHBMokdVjGG1SG-Y741v6fZPhcAvg7oRmK76oOROCXr7l_z1dKmRa7YFHMWyP6J7EEApQT7tiiZ6PwJNc3ji8SGzQPqW7xpshV4SKGOA?purpose=inline)

[medium.com](https://medium.com/%40ppraveen2150/how-to-create-a-database-table-and-perform-basic-sql-queries-in-mysql-65bfa30c6f3f?utm_source=chatgpt.com)

Practical completed

Your MySQL database is now hosted on Railway, and you can manage its tables and records through MySQL Workbench.

**Important:** Keep your database password private. Disable public networking when you no longer need external access. Railway also provides private networking and database backup options.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.railway.com\&sz=32)

Railway Docs+1



**Official guide:** [Railway MySQL Documentation](https://docs.railway.com/databases/mysql?utm_source=chatgpt.com).
