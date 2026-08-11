# Employee Database - SQL DML Commands

A SQL project demonstrating **Data Manipulation Language (DML)** and essential SQL querying techniques using an Employee Database in MySQL.

The project contains employee, department, and location data and demonstrates how to retrieve, filter, update, group, aggregate, sort, and join relational data.

---

## 📌 Project Overview

This project creates an **Employee Database** with three related tables:

* `departments`
* `location`
* `employees`

The database contains employee information such as name, gender, age, hire date, designation, department, location, and salary.

The SQL queries demonstrate practical data retrieval and analysis techniques using MySQL.

---

## 🗂️ Database Structure

### Departments

Stores department information.

| Column            | Description                  |
| ----------------- | ---------------------------- |
| `department_id`   | Unique department identifier |
| `department_name` | Name of the department       |

The database contains departments such as Software Development, Marketing, Data Science, Human Resources, Finance, IT, Operations, and others.

### Location

Stores office location information.

| Column        | Description                          |
| ------------- | ------------------------------------ |
| `location_id` | Auto-incremented location identifier |
| `location`    | Office location                      |

Locations include Chennai, Bangalore, Hyderabad, and Pune.

### Employees

Stores employee details.

| Column          | Description                |
| --------------- | -------------------------- |
| `employee_id`   | Unique employee identifier |
| `employee_name` | Employee name              |
| `gender`        | Employee gender            |
| `age`           | Employee age               |
| `hire_date`     | Employee joining date      |
| `designation`   | Job designation            |
| `department_id` | Department reference       |
| `location_id`   | Location reference         |
| `salary`        | Employee salary            |

The `employees` table uses foreign keys to establish relationships with the `departments` and `location` tables.

---

## 📚 SQL Concepts Covered

### 🔹 Database & Table Creation

* `CREATE DATABASE`
* `USE`
* `CREATE TABLE`
* Primary Keys
* Foreign Keys
* `AUTO_INCREMENT`
* `NOT NULL`

### 🔹 Data Manipulation

* `INSERT INTO`
* `UPDATE`

### 🔹 Data Retrieval

* `SELECT`
* `DISTINCT`
* Column Aliases using `AS`

### 🔹 Filtering

* `WHERE`
* Comparison Operators
* `AND`
* `IS NULL`
* `LIKE`

For example, the project filters employees based on salary, hire date, and missing designations.

### 🔹 Sorting & Limiting

* `ORDER BY`
* `ASC`
* `DESC`
* `LIMIT`

The queries include sorting employees by department and salary and retrieving a limited number of records within a specific date range.

### 🔹 Aggregate Functions

* `SUM()`
* `MIN()`
* `MAX()`
* `AVG()`
* `COUNT()`

These queries are used to calculate salary totals, minimum age, maximum salary, average salary, and employee counts.

### 🔹 Grouping

* `GROUP BY`
* `HAVING`

The project demonstrates grouping employee information by location, designation, and department and filtering grouped results using `HAVING`.

### 🔹 Joins

* `INNER JOIN`
* `LEFT JOIN`
* `RIGHT JOIN`

Joins are used to combine employee information with department and location information.

---

## 🔍 Query Examples

The project includes queries to:

* Find distinct employee salaries
* Display employee age and salary using aliases
* Find employees earning more than a specific salary
* Find employees with missing designations
* Update an employee designation
* Sort employees by department and salary
* Retrieve employees hired during a particular year
* Calculate total salary for the Finance department
* Find the minimum employee age
* Find maximum salary by location
* Calculate average salary for analyst roles
* Count employees by department
* Find locations with specific average employee ages
* Combine employee and department information using joins

---

## 📁 Repository Structure

```text
Employee-Database-SQL/
│
├── Employee_DB DML COMMANDS.sql
└── README.md
```

---

## 🛠️ Technologies Used

* **MySQL**
* **SQL**

---

## ▶️ How to Run

1. Install and open **MySQL Workbench**.
2. Open `Employee_DB DML COMMANDS.sql`.
3. Execute the database and table creation statements.
4. Insert the provided department, location, and employee records.
5. Execute the SQL queries individually or sequentially.
6. View the results in the MySQL result panel.

---

## 🎯 Learning Outcomes

This project demonstrates the ability to:

* Create relational database tables
* Insert and modify records
* Retrieve specific data using filtering
* Sort and limit query results
* Use aggregate functions
* Group and analyze data
* Apply `HAVING` conditions
* Work with multiple tables using joins
* Understand relationships between database entities

---

## 🏷️ Tags

`SQL` `MySQL` `DML` `DDL` `Database` `DBMS` `Employee Database` `SQL Queries` `SELECT` `INSERT` `UPDATE` `WHERE` `GROUP BY` `HAVING` `ORDER BY` `LIMIT` `Aggregate Functions` `SQL Joins` `INNER JOIN` `LEFT JOIN` `RIGHT JOIN` `Relational Database` `Data Analytics`

---

## 👨‍💻 Author

**Bhavya C**

GitHub: [Bhavya-Chellapandian](https://github.com/Bhavya-Chellapandian)

LinkedIn: [Bhavya C](https://www.linkedin.com/in/bhavya-chellapandian)
