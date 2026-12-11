# SQL Investigations – Filtering Login Attempts and Employee Records

## Overview

This project documents practical SQL exercises completed as part of the Google Cybersecurity Professional Certificate.

The exercises focused on using SQL queries to retrieve and filter information from organisational databases to support security-related tasks.

I used SQL filtering conditions, including `AND`, `OR`, `NOT` and `LIKE`, to examine login attempts and identify employee records relevant to security updates.

The exercises were completed using a MariaDB database environment provided through the course.

## Objectives

- Retrieve failed login attempts occurring outside business hours.
- Investigate login activity on specific dates.
- Identify login attempts originating outside a specified country.
- Filter employee records by department and office location.
- Retrieve employee records across multiple departments.
- Identify employees outside the IT department.

## Exercises Completed

### 1. Retrieve After-Hours Failed Login Attempts

**Scenario:** An incident occurred after business hours. I needed to identify unsuccessful login attempts occurring after the organisation's closing time of 18:00.

**SQL query:**

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' AND success = 0;
```

**What I did:**

- Retrieved records from the `log_in_attempts` table.
- Used `WHERE` to filter the records.
- Used `AND` to require both conditions to be met.
- Filtered for login attempts after 18:00 where the login was unsuccessful.

**Security relevance:** Filtering failed login attempts outside normal business hours can help analysts identify activity that may warrant further investigation.

### 2. Retrieve Login Attempts on Specific Dates

**Scenario:** A suspicious event was identified on 9 May 2022. I needed to retrieve login attempts from that date and the preceding day.

**SQL query:**

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-08'
OR login_date = '2022-05-09';
```

**What I did:**

- Retrieved login records from two specific dates.
- Used `OR` to return records matching either date.
- Reviewed the resulting login activity.

**Security relevance:** Filtering activity across specific dates helps establish a timeline and review events surrounding a suspected security incident.

### 3. Retrieve Login Attempts Outside Mexico

**Scenario:** Suspicious login activity was being investigated, and the activity was determined not to have originated in Mexico.

**SQL query:**

```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```

**What I did:**

- Used `LIKE` to match country values beginning with `MEX`.
- Used `%` as a wildcard to match additional characters.
- Used `NOT` to exclude matching country values.

**Security relevance:** Filtering login records by geographic information can help identify activity requiring further investigation. Geographic information alone does not establish that a login is malicious.

### 4. Retrieve Employees in Marketing

**Scenario:** The cybersecurity team needed to identify employees in the Marketing department working in offices located in the East building for security updates.

**SQL query:**

```sql
SELECT *
FROM employees
WHERE department = 'Marketing'
AND office LIKE 'East%';
```

**What I did:**

- Retrieved records from the `employees` table.
- Filtered for employees in the Marketing department.
- Used `LIKE 'East%'` to identify office values beginning with East.
- Used `AND` to ensure both conditions were satisfied.

**Security relevance:** Filtering employee records by department and location can help security teams identify systems and users affected by security updates.

### 5. Retrieve Employees in Finance or Sales

**Scenario:** The security team needed to identify employees in the Finance and Sales departments for a separate security update.

**SQL query:**

```sql
SELECT *
FROM employees
WHERE department = 'Finance'
OR department = 'Sales';
```

**What I did:**

- Retrieved employee records from the database.
- Used `OR` to include employees from either department.
- Identified the relevant employee records for the planned update.

**Security relevance:** SQL filtering can help security teams identify groups of users affected by security changes or administrative tasks.

### 6. Retrieve All Employees Not in IT

**Scenario:** Employees in the Information Technology department had already received a security update. The team needed to identify employees in all other departments.

**SQL query:**

```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```

**What I did:**

- Retrieved employee records from the `employees` table.
- Used `NOT` to exclude employees belonging to Information Technology.
- Returned employees from the remaining departments.

**Security relevance:** Excluding specific groups from database results helps identify users or systems that may still require security updates.

## SQL Concepts Demonstrated

| SQL keyword / operator | Purpose |
|---|---|
| `SELECT` | Retrieves data from a database. |
| `FROM` | Specifies the table to query. |
| `WHERE` | Filters records based on conditions. |
| `AND` | Requires all specified conditions to be true. |
| `OR` | Allows either specified condition to be true. |
| `NOT` | Reverses a condition. |
| `LIKE` | Matches text against a specified pattern. |
| `%` | Wildcard matching zero or more characters. |

## Skills Demonstrated

- SQL database querying.
- Filtering and retrieving records.
- Analysing login activity.
- Identifying failed authentication attempts.
- Working with date and time conditions.
- Filtering employee records.
- Applying logical operators to database queries.
- Using SQL to support security-related administrative tasks.

## Key Learning Outcomes

Through these exercises, I developed a practical understanding of how SQL can support cybersecurity operations.

I learned how to filter large sets of database records to identify relevant login activity, narrow results using multiple conditions and retrieve employee information for security-related tasks.

These skills provide a foundation for working with structured security data and developing more advanced log analysis capabilities.

## Coursework Context

This project was completed as part of the Google Cybersecurity Professional Certificate. It represents guided coursework exercises using a simulated organisational database, rather than an independent investigation of a real-world security incident.

The original coursework screenshots and explanations are retained as supporting evidence.
