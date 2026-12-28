# 🗄️ SQL Database Management – College Database

A beginner-friendly SQL project created to practice database creation, table management, data insertion, aggregate functions, and relationships between tables using **MySQL**.

## 🚀 Topics Covered

- Creating and selecting databases
- Creating tables using `CREATE TABLE`
- Inserting records using `INSERT INTO`
- Retrieving records using `SELECT`
- Calculating average marks using `AVG()`
- Using Primary Keys
- Creating Foreign Key relationships
- Joining multiple tables using `INNER JOIN`

## 🛠️ Technologies Used

- MySQL
- SQL

## 📂 Database Structure

This project contains three tables:

### 1. Students Table

Stores student information.

| Column | Data Type | Description |
|---|---|---|
| student_id | INT | Primary Key |
| name | VARCHAR(100) | Student Name |
| ph_number | BIGINT | Phone Number |
| city | VARCHAR(50) | City |
| marks | INT | Student Marks |

### 2. Department Table

Stores department details.

| Column | Data Type | Description |
|---|---|---|
| dept_id | INT | Primary Key |
| dept_name | VARCHAR(100) | Department Name |
| location | VARCHAR(100) | Department Location |

### 3. Employment Table

Stores employee information and connects employees with departments.

| Column | Data Type | Description |
|---|---|---|
| emp_id | INT | Primary Key |
| emp_name | VARCHAR(100) | Employee Name |
| salary | DECIMAL(10,2) | Employee Salary |
| dept_id | INT | Foreign Key |

## 🔗 Database Relationship

The `employment` table references the `department` table through `dept_id`.

```text
Department
-----------
dept_id (PK)
dept_name
location
     |
     | 1 to Many
     |
Employment
-----------
emp_id (PK)
emp_name
salary
dept_id (FK)
```

## 📊 SQL Operations Performed

**1. Calculate Average Marks**

```sql
SELECT AVG(marks) AS Average_Marks
FROM students;
```

**2. Display Student Names and Marks**

```sql
SELECT name, marks
FROM students;
```

**3. Display All Department Records**

```sql
SELECT * FROM department;
```

**4. INNER JOIN – Department and Employment**

```sql
SELECT *
FROM department
INNER JOIN employment
ON department.dept_id = employment.dept_id;
```

## 💻 How to Run

1. Install MySQL Workbench.
2. Open a new SQL query tab.
3. Copy the SQL queries from the project.
4. Execute the queries step by step.
5. View the results in the output section.

## 🎯 Learning Objective

The main objective of this project is to understand SQL fundamentals and learn how relational databases work through practical implementation.

## 👨‍💻 Author

**Om Pawar**

GitHub: [ompawar9168-design](https://github.com/ompawar9168-design)

---

⭐ If you find this project useful, don't forget to give it a star!
