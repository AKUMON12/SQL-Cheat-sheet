# SQL-Cheat-sheet

> A practical reference for commonly used MySQL commands to manage users, databases, tables, and perform queries efficiently.

---

## MySQL Binary Locations

These are the default locations where the MySQL client executable is typically installed:

* **macOS**: `/usr/local/mysql/bin`
* **Windows**: `C:\Program Files\MySQL\MySQL <version>\bin`
* **XAMPP**: `/xampp/mysql/bin`

Knowing this path is important when running MySQL commands from the terminal.

---

## Add MySQL to Your PATH

Adding MySQL to your system `PATH` allows you to run the `mysql` command from any terminal directory.

```bash
# For the current terminal session only
export PATH=${PATH}:/usr/local/mysql/bin

# Permanently (macOS / Linux)
echo 'export PATH="/usr/local/mysql/bin:$PATH"' >> ~/.bash_profile
```

**Windows Guide**:
Follow this step-by-step tutorial to add MySQL to your PATH on Windows:
[https://www.qualitestgroup.com/resources/knowledge-center/how-to-guide/add-mysql-path-windows/](https://www.qualitestgroup.com/resources/knowledge-center/how-to-guide/add-mysql-path-windows/)

---

## 🔐 Login & Setup

```bash
mysql -u root -p
```

```bash
# Add MySQL to PATH (macOS/Linux)
export PATH="/usr/local/mysql/bin:$PATH"
```

---

## 👤 User Management

```sql
-- Create user
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'password';

-- Grant permissions
GRANT ALL PRIVILEGES ON *.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;

-- View permissions
SHOW GRANTS FOR 'appuser'@'localhost';

-- Remove user
DROP USER 'appuser'@'localhost';
```

✅ **Real-world use**:
Create separate users for **apps**, **admins**, and **read-only reporting**.

---

### Create a New User

Creates a new user restricted to connecting from `localhost`.

```sql
CREATE USER 'someuser'@'localhost' IDENTIFIED BY 'somepassword';
```

---

### Grant All Privileges on All Databases

Gives the user full access to all databases and tables.

```sql
GRANT ALL PRIVILEGES ON *.* TO 'someuser'@'localhost';
FLUSH PRIVILEGES;
```

---

### Show User Grants

Lists all permissions granted to a specific user.

```sql
SHOW GRANTS FOR 'someuser'@'localhost';
```

---

### Remove All Grants

Revokes all privileges and the ability to grant privileges.

```sql
REVOKE ALL PRIVILEGES, GRANT OPTION FROM 'someuser'@'localhost';
```

---

### Delete a User

Completely removes a user from MySQL.

```sql
DROP USER 'someuser'@'localhost';
```

---

### Exit MySQL

```sql
exit;
```

---

##🗄️ Database Management

### Show All Databases

```sql
SHOW DATABASES;
```

---

### Create a Database

```sql
CREATE DATABASE acme;
```

✅ **Best practice**:
Use one database per application or service.

---

### Delete a Database

⚠️ This permanently deletes the database and all its data.

```sql
DROP DATABASE acme;
```

---

### Select a Database

Sets the active database for subsequent queries.

```sql
USE acme;
```

---

##📋Table Management

### Create a Table

Creates a `users` table with various data types and a primary key.

```sql
CREATE TABLE users(
  id INT AUTO_INCREMENT,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  email VARCHAR(50),
  password VARCHAR(20),
  location VARCHAR(100),
  dept VARCHAR(100),
  is_admin TINYINT(1),
  register_date DATETIME,
  PRIMARY KEY(id)
);
```

---

### Delete / Drop a Table

```sql
DROP TABLE tablename;
```

---

### Show Tables in Current Database

```sql
SHOW TABLES;
```

---

## Insert Data

### Insert a Single Row

```sql
INSERT INTO users 
(first_name, last_name, email, password, location, dept, is_admin, register_date) 
VALUES 
('Brad', 'Traversy', 'brad@gmail.com', '123456','Massachusetts', 'development', 1, NOW());
```

---

### Insert Multiple Rows

```sql
INSERT INTO users 
(first_name, last_name, email, password, location, dept, is_admin, register_date) 
VALUES
('Fred', 'Smith', 'fred@gmail.com', '123456', 'New York', 'design', 0, NOW()),
('Sara', 'Watson', 'sara@gmail.com', '123456', 'New York', 'design', 0, NOW()),
('Will', 'Jackson', 'will@yahoo.com', '123456', 'Rhode Island', 'development', 1, NOW()),
('Paula', 'Johnson', 'paula@yahoo.com', '123456', 'Massachusetts', 'sales', 0, NOW()),
('Tom', 'Spears', 'tom@yahoo.com', '123456', 'Massachusetts', 'sales', 0, NOW());
```

---

## Selecting Data

### Select All or Specific Columns

```sql
SELECT * FROM users;
SELECT first_name, last_name FROM users;
```

---

### WHERE Clause (Filtering)

```sql
SELECT * FROM users WHERE location='Massachusetts';
SELECT * FROM users WHERE location='Massachusetts' AND dept='sales';
SELECT * FROM users WHERE is_admin = 1;
SELECT * FROM users WHERE is_admin > 0;
```

---

### Delete a Row

```sql
DELETE FROM users WHERE id = 6;
```

---

### Update a Row

```sql
UPDATE users SET email = 'freddy@gmail.com' WHERE id = 2;
```

---

## Altering Tables

### Add a New Column

```sql
ALTER TABLE users ADD age VARCHAR(3);
```

---

### Modify an Existing Column

```sql
ALTER TABLE users MODIFY COLUMN age INT(3);
```

---

## Sorting and Formatting

### Order Results

```sql
SELECT * FROM users ORDER BY last_name ASC;
SELECT * FROM users ORDER BY last_name DESC;
```

---

### Concatenate Columns

```sql
SELECT CONCAT(first_name, ' ', last_name) AS Name, dept FROM users;
```

---

### Select Distinct Values

```sql
SELECT DISTINCT location FROM users;
```

---

## Filtering Techniques

### BETWEEN

```sql
SELECT * FROM users WHERE age BETWEEN 20 AND 25;
```

---

### LIKE (Pattern Matching)

```sql
SELECT * FROM users WHERE dept LIKE 'd%';
SELECT * FROM users WHERE dept LIKE 'dev%';
SELECT * FROM users WHERE dept LIKE '%t';
SELECT * FROM users WHERE dept LIKE '%e%';
```

---

### NOT LIKE

```sql
SELECT * FROM users WHERE dept NOT LIKE 'd%';
```

---

### IN Clause

```sql
SELECT * FROM users WHERE dept IN ('design', 'sales');
```

---

## Indexes

### Create and Remove Index

Indexes improve query performance on large tables.

```sql
CREATE INDEX LIndex ON users(location);
DROP INDEX LIndex ON users;
```

---

## Relationships & Joins

### Create Posts Table with Foreign Key

```sql
CREATE TABLE posts(
  id INT AUTO_INCREMENT,
  user_id INT,
  title VARCHAR(100),
  body TEXT,
  publish_date DATETIME DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY(id),
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

---

### Insert Data into Posts

```sql
INSERT INTO posts(user_id, title, body) VALUES
(1, 'Post One', 'This is post one'),
(3, 'Post Two', 'This is post two'),
(1, 'Post Three', 'This is post three'),
(2, 'Post Four', 'This is post four'),
(5, 'Post Five', 'This is post five'),
(4, 'Post Six', 'This is post six'),
(2, 'Post Seven', 'This is post seven'),
(1, 'Post Eight', 'This is post eight'),
(3, 'Post Nine', 'This is post none'),
(4, 'Post Ten', 'This is post ten');
```

---

### INNER JOIN

```sql
SELECT
  users.first_name,
  users.last_name,
  posts.title,
  posts.publish_date
FROM users
INNER JOIN posts
ON users.id = posts.user_id
ORDER BY posts.title;
```

---

### Create Comments Table with Two Foreign Keys

```sql
CREATE TABLE comments(
  id INT AUTO_INCREMENT,
  post_id INT,
  user_id INT,
  body TEXT,
  publish_date DATETIME DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY(id),
  FOREIGN KEY(user_id) REFERENCES users(id),
  FOREIGN KEY(post_id) REFERENCES posts(id)
);
```

---

### Insert Data into Comments

```sql
INSERT INTO comments(post_id, user_id, body) VALUES
(1, 3, 'This is comment one'),
(2, 1, 'This is comment two'),
(5, 3, 'This is comment three'),
(2, 4, 'This is comment four'),
(1, 2, 'This is comment five'),
(3, 1, 'This is comment six'),
(3, 2, 'This is comment six'),
(5, 4, 'This is comment seven'),
(2, 3, 'This is comment seven');
```

---

### LEFT JOIN

```sql
SELECT
  comments.body,
  posts.title
FROM comments
LEFT JOIN posts ON posts.id = comments.post_id
ORDER BY posts.title;
```

---

### Join Multiple Tables

```sql
SELECT
  comments.body,
  posts.title,
  users.first_name,
  users.last_name
FROM comments
INNER JOIN posts ON posts.id = comments.post_id
INNER JOIN users ON users.id = comments.user_id
ORDER BY posts.title;
```

---

## Aggregate Functions

```sql
SELECT COUNT(id) FROM users;
SELECT MAX(age) FROM users;
SELECT MIN(age) FROM users;
SELECT SUM(age) FROM users;
SELECT UCASE(first_name), LCASE(last_name) FROM users;
```

---

## GROUP BY & HAVING

```sql
SELECT age, COUNT(age) FROM users GROUP BY age;
SELECT age, COUNT(age) FROM users WHERE age > 20 GROUP BY age;
SELECT age, COUNT(age) FROM users GROUP BY age HAVING COUNT(age) >= 2;
```

---
