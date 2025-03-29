# SQL Fundamentals — THM Cyber Security 101

SQL (Structured Query Language) is the standard language for **managing and manipulating databases**. It is essential for retrieving, inserting, updating, and deleting data from relational databases — and understanding it is crucial for both **web development** and **cybersecurity**.

---

## 1. Databases & Tables

- **Database** — A structured collection of data organised into one or more tables.
- **Table** — A collection of rows (records) and columns (fields), storing data in a specific format.
- **Row** — A single data record; contains one value per column.
- **Column** — Represents a specific attribute of the data; holds values of a single type (e.g., integer, string).

> **Analogy:** A database is like a **library** — each table is a book, each row is a page, and each column is a chapter.

---

## 2. Core SQL Operations (CRUD)

### SELECT — Retrieve Data

```sql
SELECT column1, column2 FROM table_name;

-- To retrieve all columns:
SELECT * FROM table_name;

-- Example: Get names and emails from the users table:
SELECT name, email FROM users;
```

> **Analogy:** SELECT is like asking the database, *"Show me this data."*

---

### INSERT — Add Data

```sql
INSERT INTO table_name (column1, column2) VALUES (value1, value2);

-- Example: Add a new user:
INSERT INTO users (name, email) VALUES ('Alice', 'alice@example.com');
```

> **Analogy:** INSERT is like **writing a new page** in the book.

---

### UPDATE — Modify Data

```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;

-- Example: Update a user's email:
UPDATE users SET email = 'alice.new@example.com' WHERE id = 1;
```

> **Analogy:** UPDATE is like **editing a page** in the book.

---

### DELETE — Remove Data

```sql
DELETE FROM table_name WHERE condition;

-- Example: Remove a user:
DELETE FROM users WHERE id = 1;
```

> **Analogy:** DELETE is like **erasing a page** from the book.

---

## 3. Filtering Data — WHERE Clause

The `WHERE` clause filters rows based on specified conditions.

```sql
SELECT column1, column2 FROM table_name WHERE condition;

-- Example: Find users older than 30:
SELECT name FROM users WHERE age > 30;
```

### WHERE Operators

| Operator    | Meaning                        |
|-------------|--------------------------------|
| `=`         | Equal to                       |
| `>`         | Greater than                   |
| `<`         | Less than                      |
| `BETWEEN`   | Within a range of values       |
| `IN`        | Matches any value in a list    |
| `LIKE`      | Pattern matching               |
| `AND`, `OR` | Combine multiple conditions    |

> **Analogy:** WHERE is like **filtering out the unwanted data** — only keeping relevant pages.

---

## 4. Sorting Data — ORDER BY

The `ORDER BY` clause sorts results in ascending or descending order.

```sql
SELECT column1, column2 FROM table_name ORDER BY column1 ASC|DESC;

-- Example: Sort users by age, youngest to oldest:
SELECT name, age FROM users ORDER BY age ASC;
```

- `ASC` — ascending (default)
- `DESC` — descending

> **Analogy:** ORDER BY is like **alphabetising a list** — arranging data in a specific order.

---

## 5. Joins — Combining Data from Multiple Tables

`JOIN` combines rows from two or more tables based on a shared related column.

### Types of Joins

| Join Type        | Behaviour                                                                                      |
|------------------|-----------------------------------------------------------------------------------------------|
| `INNER JOIN`     | Returns only rows with matching values in **both** tables                                     |
| `LEFT JOIN`      | All rows from the left table; matched rows from the right. Unmatched right rows → `NULL`      |
| `RIGHT JOIN`     | All rows from the right table; matched rows from the left. Unmatched left rows → `NULL`       |
| `FULL JOIN`      | All rows when there is a match in **either** table                                            |

```sql
-- Example: Get users and their orders:
SELECT users.name, orders.order_id
FROM users
INNER JOIN orders ON users.id = orders.user_id;
```

> **Analogy:** JOIN is like **reading two books and combining the relevant information** from both.

---

## 6. Aggregation Functions

SQL provides built-in functions to perform calculations across rows.

| Function  | Returns                              |
|-----------|--------------------------------------|
| `COUNT()` | Number of rows                       |
| `SUM()`   | Sum of a numeric column              |
| `AVG()`   | Average value of a numeric column    |
| `MIN()`   | Minimum value                        |
| `MAX()`   | Maximum value                        |

```sql
-- Example: Count total users:
SELECT COUNT(*) FROM users;
```

> **Analogy:** Aggregation functions are like **measurement tools** — they summarise the data.

---

## 7. GROUP BY Clause

Groups rows with the same values into summary rows. Typically used alongside aggregation functions.

```sql
SELECT column1, COUNT(column2) FROM table_name GROUP BY column1;

-- Example: Count orders placed by each user:
SELECT user_id, COUNT(order_id) FROM orders GROUP BY user_id;
```

> **Analogy:** GROUP BY is like **sorting pages into different chapters** — grouping similar items together for counting or calculation.

---

## 8. HAVING Clause

Filters data **after** grouping and aggregation. Unlike `WHERE` (which filters before grouping), `HAVING` filters the aggregated result.

```sql
SELECT column1, COUNT(column2) FROM table_name GROUP BY column1 HAVING COUNT(column2) > 5;

-- Example: Find users who placed more than 3 orders:
SELECT user_id, COUNT(order_id) FROM orders GROUP BY user_id HAVING COUNT(order_id) > 3;
```

> **Analogy:** HAVING is like **checking the results after summarising pages** — sorting through your findings after the aggregates are calculated.

---

## SQL Security Concerns

### 1. SQL Injection

SQL Injection is an attack where malicious SQL queries are inserted into an input field, allowing an attacker to execute arbitrary SQL commands on the database.

**Example — vulnerable query:**
```sql
SELECT * FROM users WHERE username = 'admin' AND password = 'password';
```

An attacker inputs `' OR 1=1 --`, which bypasses authentication entirely and grants unauthorised access.

**Prevention:**

- **Prepared Statements** — Use placeholders instead of embedding user input directly:
  ```sql
  SELECT * FROM users WHERE username = ? AND password = ?;
  ```
- **Input Validation** — Sanitise and validate all user inputs to remove harmful characters.

---

### 2. Principle of Least Privilege

Grant users only the **minimum level of access** necessary to perform their tasks.

- A regular user should not have administrative privileges on the database.
- Limit access to sensitive data and actions based on role.

---

### 3. Secure Database Configuration

- Use **strong passwords** for all database accounts.
- **Disable unnecessary services** and features.
- **Encrypt sensitive data** stored in the database.

---

### 4. SQL Query Optimisation (Security & Performance)

Poorly optimised queries can open the door to **denial-of-service (DoS) attacks** or excessive resource consumption on large datasets.

- **Indexes** — Add indexes on frequently queried columns to speed up searches.
- **EXPLAIN Command** — Analyse query performance and identify bottlenecks:
  ```sql
  EXPLAIN SELECT * FROM users WHERE age > 30;
  ```
- **LIMIT Clause** — Restrict the number of rows returned to prevent overload:
  ```sql
  SELECT * FROM users LIMIT 100;
  ```

---

## Master Analogy Reference

| Concept       | Analogy                                                              |
|---------------|----------------------------------------------------------------------|
| Database      | A library                                                            |
| Table         | A book in the library                                                |
| Row           | A page in the book                                                   |
| Column        | A chapter in the book                                                |
| SELECT        | Asking for a specific book/page                                      |
| INSERT        | Writing a new page                                                   |
| UPDATE        | Editing an existing page                                             |
| DELETE        | Erasing a page                                                       |
| WHERE         | Choosing only pages with specific information                        |
| ORDER BY      | Alphabetising a list                                                 |
| JOIN          | Reading two books and combining the relevant information             |
| GROUP BY      | Sorting pages into different chapters                                |
| HAVING        | Checking results after summarising pages                             |
| Aggregation   | Measurement tools — they summarise or count the data                 |

---

## Conclusion

SQL is essential for **managing and interacting with relational databases**. Mastery of the core CRUD operations (Create, Read, Update, Delete), combined with filtering, sorting, joining, aggregation, and security awareness, prepares you for both web development and cybersecurity work — from analysing data to defending against SQL injection attacks.

---
_@kayShahbaaz_