# 🐬 SQL / MySQL Cheat Sheet (With Definitions)

> A practical, beginner-to-intermediate reference for MySQL commands, including **what each command does**, **why it matters**, and **real-world usage patterns**.

---

## 📍 MySQL Binary Locations

These are the default locations where the MySQL client executable is installed. You need this path to run `mysql` from the terminal.

* **macOS**: `/usr/local/mysql/bin`
* **Windows**: `C:\Program Files\MySQL\MySQL <version>\bin`
* **XAMPP**: `/xampp/mysql/bin`

**Definition**:
The *MySQL binary* is the actual program (`mysql`) that lets you interact with databases from the command line.

---

## 🔧 Add MySQL to Your PATH

```bash
# Current session only
export PATH=${PATH}:/usr/local/mysql/bin
```

**Definition**:
Temporarily adds MySQL to your system path so the `mysql` command works in the current terminal session.

```bash
# Permanently (macOS / Linux)
echo 'export PATH="/usr/local/mysql/bin:$PATH"' >> ~/.bash_profile
```

**Definition**:
Permanently adds MySQL to your PATH so it’s available every time you open a terminal.

📌 **Why this matters**:
Without this, you must type the full path to `mysql` every time.

---

## 🔐 Login & Setup

```bash
mysql -u root -p
```

**Definition**:
Logs into the MySQL server as the `root` user and prompts for a password.

* `-u root` → username
* `-p` → ask for password

📌 **Real-world tip**:
Avoid using `root` for applications—create dedicated users instead.

---

## 👤 User Management

### Create a User

```sql
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'password';
```

**Definition**:
Creates a new MySQL user who can connect only from `localhost`.

📌 **Use case**:
Create separate users for applications, admins, and reporting tools.

---

### Grant Privileges

```sql
GRANT ALL PRIVILEGES ON *.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
```

**Definition**:
Gives the user full access to all databases and reloads permission tables.

⚠️ **Best practice**:
In production, grant only the permissions the user actually needs.

---

### Show User Permissions

```sql
SHOW GRANTS FOR 'appuser'@'localhost';
```

**Definition**:
Displays all privileges assigned to a specific user.

---

### Revoke Permissions

```sql
REVOKE ALL PRIVILEGES, GRANT OPTION FROM 'appuser'@'localhost';
```

**Definition**:
Removes all permissions and the ability to grant permissions to others.

---

### Delete a User

```sql
DROP USER 'appuser'@'localhost';
```

**Definition**:
Completely removes the user account from MySQL.

---

### Exit MySQL

```sql
exit;
```

**Definition**:
Closes the MySQL interactive shell.

---

## 🗄️ Database Management

### Show Databases

```sql
SHOW DATABASES;
```

**Definition**:
Lists all databases the current user has access to.

---

### Create a Database

```sql
CREATE DATABASE acme;
```

**Definition**:
Creates a new database named `acme`.

📌 **Best practice**:
Use one database per application or service.

---

### Select a Database

```sql
USE acme;
```

**Definition**:
Sets `acme` as the active database for all subsequent queries.

---

### Delete a Database

```sql
DROP DATABASE acme;
```

**Definition**:
Permanently deletes the database and all its tables.

⚠️ **Danger**:
This action cannot be undone.

---

## 📋 Table Management

### Create a Table

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  email VARCHAR(50),
  password VARCHAR(20),
  location VARCHAR(100),
  dept VARCHAR(100),
  is_admin TINYINT(1),
  register_date DATETIME,
  PRIMARY KEY (id)
);
```

**Definition**:
Creates a `users` table with typed columns and a primary key.

* `AUTO_INCREMENT` → automatically increases ID
* `PRIMARY KEY` → uniquely identifies each row

📌 **Real-world note**:
Passwords should be **hashed**, not stored as plain text.

---

### Show Tables

```sql
SHOW TABLES;
```

**Definition**:
Lists all tables in the currently selected database.

---

### Drop a Table

```sql
DROP TABLE users;
```

**Definition**:
Deletes the table and all stored data.

---

## ✍️ Insert Data

### Insert One Row

```sql
INSERT INTO users
(first_name, last_name, email, password, location, dept, is_admin, register_date)
VALUES
('Brad', 'Traversy', 'brad@gmail.com', '123456', 'Massachusetts', 'development', 1, NOW());
```

**Definition**:
Adds a single record (row) into the `users` table.

📌 **Best practice**:
Always specify column names to prevent schema-change errors.

---

### Insert Multiple Rows

```sql
INSERT INTO users (...) VALUES (...), (...), (...);
```

**Definition**:
Inserts multiple records in a single query for better performance.

---

## 🔍 Selecting Data

### Basic Select

```sql
SELECT * FROM users;
```

**Definition**:
Retrieves all columns and all rows from the table.

⚠️ **Production tip**:
Avoid `SELECT *`; request only needed columns.

---

### Select Specific Columns

```sql
SELECT first_name, last_name FROM users;
```

**Definition**:
Returns only the selected columns.

---

### WHERE Clause

```sql
SELECT * FROM users WHERE location = 'Massachusetts';
```

**Definition**:
Filters rows based on a condition.

```sql
SELECT * FROM users WHERE location='Massachusetts' AND dept='sales';
```

**Definition**:
Applies multiple filtering conditions.

---

## ✏️ Update & Delete

### Update Rows

```sql
UPDATE users
SET email = 'freddy@gmail.com'
WHERE id = 2;
```

**Definition**:
Modifies existing data in a table.

⚠️ **Critical rule**:
Always run a `SELECT` with the same `WHERE` clause first.

---

### Delete Rows

```sql
DELETE FROM users WHERE id = 6;
```

**Definition**:
Removes specific rows from a table.

❌ `DELETE FROM users;` deletes **everything**.

---

## 🧱 Altering Tables

### Add Column

```sql
ALTER TABLE users ADD age VARCHAR(3);
```

**Definition**:
Adds a new column to an existing table.

---

### Modify Column

```sql
ALTER TABLE users MODIFY COLUMN age INT(3);
```

**Definition**:
Changes the data type or constraints of a column.

---

## 📊 Sorting & Formatting

### Order By

```sql
SELECT * FROM users ORDER BY last_name ASC;
```

**Definition**:
Sorts results alphabetically (ascending).

---

### Concatenate Columns

```sql
SELECT CONCAT(first_name, ' ', last_name) AS Name FROM users;
```

**Definition**:
Combines multiple columns into one output field.

---

## 🔎 Filtering Techniques

### LIKE

```sql
SELECT * FROM users WHERE dept LIKE 'dev%';
```

**Definition**:
Searches using pattern matching (`%` = wildcard).

---

### BETWEEN

```sql
SELECT * FROM users WHERE age BETWEEN 20 AND 25;
```

**Definition**:
Filters values within a numeric range.

---

### IN

```sql
SELECT * FROM users WHERE dept IN ('design', 'sales');
```

**Definition**:
Matches any value in a provided list.

---

## ⚡ Indexes

```sql
CREATE INDEX idx_location ON users(location);
```

**Definition**:
Improves query performance on frequently searched columns.

📌 **Use indexes for**:
`WHERE`, `JOIN`, `ORDER BY`

---

## 🔗 Relationships & Joins

### Foreign Key Table

```sql
CREATE TABLE posts (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT,
  title VARCHAR(100),
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

**Definition**:
Creates a relationship between `posts` and `users`.

---

### INNER JOIN

```sql
SELECT users.first_name, posts.title
FROM users
INNER JOIN posts ON users.id = posts.user_id;
```

**Definition**:
Returns rows where data exists in **both** tables.

---

### LEFT JOIN

```sql
SELECT users.first_name, posts.title
FROM users
LEFT JOIN posts ON users.id = posts.user_id;
```

**Definition**:
Returns **all users**, even those without posts.

---

## 📊 Aggregate Functions

```sql
SELECT COUNT(id) FROM users;
```

**Definition**:
Counts total rows.

```sql
SELECT MAX(age), MIN(age) FROM users;
```

**Definition**:
Finds highest and lowest values.

---

## 🧮 GROUP BY & HAVING

```sql
SELECT dept, COUNT(*)
FROM users
GROUP BY dept;
```

**Definition**:
Groups rows and applies aggregate functions per group.

```sql
HAVING COUNT(*) >= 2;
```

**Definition**:
Filters grouped results (used **after** `GROUP BY`).

---

## 🧠 Schema Diagram (Mermaid)

```mermaid
erDiagram
    USERS ||--o{ POSTS : writes
    POSTS ||--o{ COMMENTS : has
    USERS ||--o{ COMMENTS : makes
```

**Definition**:
Visual representation of table relationships in a real-world system.

---
