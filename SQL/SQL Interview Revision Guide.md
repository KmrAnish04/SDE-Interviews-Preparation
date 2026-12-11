# SQL Interview Revision Guide

Dec 5, 2026 · @Anish

## Your plan

Spend about two hours tonight on fundamentals, a full day tomorrow on the harder topics and practice, and Monday morning on a fast recap.

| When             | Read in this guide                                      | Practice in the lab                                                                    | Time    |
| ---------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------- | ------- |
| Saturday night   | 1 Foundations, 2 Basic querying, 3 Aggregation, 4 Joins | Levels 1 to 3                                                                          | 2 hours |
| Sunday morning   | 5 Subqueries and CTEs, 6 Functions, 7 Window functions  | Levels 4 and 5                                                                         | 3 hours |
| Sunday afternoon | 8 Changing data, 9 Advanced concepts                    | Playground: try INSERT, UPDATE, DELETE and CREATE INDEX, then say each answer out loud | 2 hours |
| Sunday evening   | 10 Query patterns, 11 JavaScript and SQL                | Level 6 (interview classics)                                                           | 2 hours |
| Monday morning   | 12 Rapid-fire definitions, 13 Checklist                 | Redo every exercise you got wrong                                                      | 1 hour  |

**Starting on Sunday evening instead?** Four blocks cover the highest-value material:

1. 90 minutes: sections 3 and 4 (aggregation, joins), then lab Levels 2 and 3.
2. 90 minutes: sections 5 and 7 (subqueries, CTEs, window functions), then lab Levels 4 and 5.
3. 60 minutes: sections 9 and 10 (indexes, transactions, interview patterns), then lab Level 6.
4. Monday morning, 45 minutes: skim sections 1, 2, 6 and 11, say the section 12 answers aloud, redo every exercise you missed, and tick the checklist.

For each topic, read the section once, close it, then write the queries from memory in the lab. Reading alone does not bring syntax back; typing does.

Examples use standard SQL and were run on SQLite. Where MySQL, PostgreSQL or SQL Server differ, the difference is flagged. Interviewers usually care about the idea more than the dialect.

All examples use the same small database: `departments`, `employees`, `customers`, `products`, `orders` and `order_items`. The [SQL Practice Lab](https://claude.ai/artifact/L9oWrsAP4JLTP18Bj7TeHF) has it preloaded, so you can run every query here as written in its Playground, and work through 53 graded exercises on the same data.

## 1. Foundations

SQL (Structured Query Language) is the standard declarative language for storing and querying data in relational databases: you describe the result you want, and the database engine decides how to produce it.

### Vocabulary

| Term                      | Meaning                                                                              |
| ------------------------- | ------------------------------------------------------------------------------------ |
| Database                  | An organised collection of related tables                                            |
| Table (relation)          | Rows and columns describing one kind of thing, such as employees                     |
| Row (record, tuple)       | One entry in a table, such as one employee                                           |
| Column (field, attribute) | One property with a fixed data type, such as salary                                  |
| Schema                    | The structure of the database: tables, columns, types, constraints, relationships    |
| Primary key               | Column(s) that uniquely identify each row; never NULL                                |
| Foreign key               | Column that references the primary key of another table; enforces the relationship   |
| Index                     | A separate structure that speeds up lookups on a column at the cost of slower writes |
| View                      | A saved query that behaves like a virtual table                                      |
| NULL                      | A missing or unknown value; not zero and not an empty string                         |

### Statement categories

| Category | Full name                    | Statements                                 |
| -------- | ---------------------------- | ------------------------------------------ |
| DQL      | Data Query Language          | SELECT (many textbooks group it under DML) |
| DML      | Data Manipulation Language   | INSERT, UPDATE, DELETE, MERGE              |
| DDL      | Data Definition Language     | CREATE, ALTER, DROP, TRUNCATE              |
| DCL      | Data Control Language        | GRANT, REVOKE                              |
| TCL      | Transaction Control Language | BEGIN, COMMIT, ROLLBACK, SAVEPOINT         |

Check the [Types of Commands](./Topic%20Notes/TypesOfCmds.md) notes for a quick reference.

### Keys

| Key           | Definition                                                                       |
| ------------- | -------------------------------------------------------------------------------- |
| Super key     | Any set of columns that uniquely identifies a row                                |
| Candidate key | A minimal super key: remove any column and uniqueness is lost                    |
| Primary key   | The candidate key chosen as the main identifier; one per table; no NULLs         |
| Alternate key | A candidate key that was not chosen as primary, such as email                    |
| Unique key    | Enforces uniqueness but allows NULL (how many NULLs depends on the database)     |
| Composite key | A key made of two or more columns                                                |
| Foreign key   | A column that must match a key in another table (or be NULL)                     |
| Surrogate key | A system-generated id with no business meaning, such as an auto-increment number |
| Natural key   | A real-world attribute that is unique, such as a passport number                 |

Check the [Types of Keys](./Topic%20Notes/TypesOfKeys.md) notes for a quick reference.

### Constraints

A constraint is a rule the database enforces on every write. The six to know are NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, CHECK and DEFAULT. This table uses most of them:

```sql
CREATE TABLE orders (
  order_id    INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES customers(customer_id),
  order_date  TEXT    NOT NULL,
  status      TEXT    NOT NULL DEFAULT 'pending'
              CHECK (status IN ('pending', 'shipped', 'completed', 'cancelled'))
);
```

### Relationships

- **One-to-many:** one department has many employees. The foreign key sits on the "many" side (`employees.dept_id`).
- **Many-to-many:** an order has many products and a product appears in many orders. A junction table (`order_items`) holds one foreign key to each side.
- **One-to-one:** a user and their profile. A foreign key with a UNIQUE constraint on the child table.

### The practice database

| Table        | Columns                                                                            | Notes                                                                      |
| ------------ | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| departments  | dept\_id, dept\_name, location                                                     | 5 rows. Legal has no employees                                             |
| employees    | emp\_id, first\_name, last\_name, email, hire\_date, salary, dept\_id, manager\_id | 14 rows. manager\_id points back at emp\_id. Sameer Khan has no department |
| customers    | customer\_id, name, email, city, signup\_date                                      | 10 rows. Two have no email, two have never ordered                         |
| products     | product\_id, product\_name, category, price                                        | 8 rows. Webcam has never been ordered                                      |
| orders       | order\_id, customer\_id, order\_date, status                                       | 24 rows, from January 2025 to November 2026                                |
| order\_items | order\_item\_id, order\_id, product\_id, quantity, unit\_price                     | 36 rows. The junction between orders and products                          |

Dates are stored as `YYYY-MM-DD` text and money as whole rupees, to keep the examples simple. In a real system use DATE or TIMESTAMP and DECIMAL.

## 2. Basic querying

A SELECT reads rows from a table, filters them with WHERE and sorts them with ORDER BY, but the database processes the clauses in a different order from the one you write them in.

```sql
SELECT first_name, last_name, salary
FROM employees
WHERE dept_id = 1
ORDER BY salary DESC;
```

Returns the five Engineering employees, highest salary first: Asha (180000), Rohan (120000), Priya (120000), Karan (95000), Neha (90000).

### Logical order of execution

1. FROM and JOIN: pick the tables and combine them
2. WHERE: filter individual rows
3. GROUP BY: form groups
4. HAVING: filter groups
5. SELECT: compute expressions and aliases (window functions run here)
6. DISTINCT: remove duplicate rows
7. ORDER BY: sort the result
8. LIMIT / OFFSET: keep only some rows

Two consequences interviewers like to ask about: a column alias defined in SELECT cannot be used in WHERE (WHERE runs first), but it can be used in ORDER BY (which runs after). A window function cannot be used in WHERE for the same reason.

### Filtering operators

| Operator                 | Example                           | Meaning                                             |
| ------------------------ | --------------------------------- | --------------------------------------------------- |
| `=`, `<>` (or `!=`)      | `dept_id = 1`                     | Equal, not equal                                    |
| `<`, `<=`, `>`, `>=`     | `salary >= 90000`                 | Comparisons                                         |
| `BETWEEN a AND b`        | `salary BETWEEN 80000 AND 120000` | Inclusive of both ends                              |
| `IN (...)`               | `dept_id IN (1, 2)`               | Matches any value in the list                       |
| `LIKE`                   | `name LIKE 'A%'`                  | `%` is any number of characters, `_` is exactly one |
| `IS NULL`, `IS NOT NULL` | `email IS NULL`                   | The only correct way to test for NULL               |
| `AND`, `OR`, `NOT`       | `a AND (b OR c)`                  | AND binds tighter than OR                           |

```sql
SELECT first_name, salary, dept_id
FROM employees
WHERE salary BETWEEN 80000 AND 120000 AND dept_id IN (1, 2);
```

Returns 6 rows: Rohan, Priya, Karan, Neha, Sneha and Arjun.

```sql
SELECT name FROM customers WHERE name LIKE '%'A;      -- starts with A: Aarav Sharma
SELECT name FROM customers WHERE name LIKE '%an';     -- ends with "an": Zoya Khan
SELECT name FROM customers WHERE name LIKE '_oya%';   -- any one letter, then "oya": Zoya Khan
```

LIKE is case-insensitive by default in MySQL, SQL Server and SQLite, but case-sensitive in PostgreSQL (use `ILIKE` there).

### AND before OR

```sql
-- Parsed as: dept 1, OR (dept 2 AND salary > 100000)  -> 6 rows
SELECT first_name FROM employees
WHERE dept_id = 1 OR dept_id = 2 AND salary > 100000;

-- What was probably meant  -> 4 rows (Asha, Rohan, Priya, Vikram)
SELECT first_name FROM employees
WHERE (dept_id = 1 OR dept_id = 2) AND salary > 100000;
```

When mixing AND and OR, always use parentheses.

### DISTINCT, ORDER BY and paging

```sql
SELECT DISTINCT city FROM customers ORDER BY city;   -- 7 distinct cities

SELECT first_name, salary FROM employees
ORDER BY salary DESC LIMIT 3;                        -- Asha, Vikram, Anil

SELECT first_name, salary FROM employees
ORDER BY salary DESC LIMIT 3 OFFSET 3;               -- page 2: Rohan, Priya, Rahul
```

ORDER BY sorts ascending by default and accepts several columns (`ORDER BY dept_id, salary DESC`). Without an ORDER BY, row order is not guaranteed. Where NULLs sort differs by database; use `NULLS FIRST` or `NULLS LAST` where supported.

| Database                  | Limit the number of rows                                     |
| ------------------------- | ------------------------------------------------------------ |
| MySQL, PostgreSQL, SQLite | `LIMIT 3 OFFSET 3`                                           |
| SQL Server                | `SELECT TOP 3 ...` or `OFFSET 3 ROWS FETCH NEXT 3 ROWS ONLY` |
| Oracle 12c+, standard SQL | `OFFSET 3 ROWS FETCH NEXT 3 ROWS ONLY`                       |

### Aliases and expressions

```sql
SELECT first_name || ' ' || last_name AS full_name,
       salary * 12              AS annual_salary
FROM employees
ORDER BY annual_salary DESC LIMIT 3;
```

Returns Asha Rao (2160000), Vikram Shah (1800000), Anil Kumar (1560000). String concatenation is `||` in standard SQL, PostgreSQL, Oracle and SQLite; `CONCAT()` in MySQL (and available in SQL Server and PostgreSQL); `+` in SQL Server.

### NULL traps

NULL means unknown, so any comparison with it (even `NULL = NULL`) evaluates to UNKNOWN, not TRUE. WHERE keeps only rows where the condition is TRUE.

```sql
SELECT first_name FROM employees WHERE dept_id = NULL;   -- 0 rows. Never works
SELECT first_name FROM employees WHERE dept_id IS NULL;  -- Sameer

SELECT first_name FROM employees WHERE dept_id <> 1;     -- 8 rows: Sameer is silently missing
SELECT first_name FROM employees WHERE dept_id <> 1 OR dept_id IS NULL;  -- 9 rows
```

## 3. Aggregation

Aggregate functions collapse many rows into one value; GROUP BY does that once per group, and HAVING filters the groups afterwards.

| Function               | Returns                             | NULL behaviour                                 |
| ---------------------- | ----------------------------------- | ---------------------------------------------- |
| `COUNT(*)`             | Number of rows                      | Counts every row                               |
| `COUNT(col)`           | Number of non-NULL values           | Skips NULLs                                    |
| `COUNT(DISTINCT col)`  | Number of different non-NULL values | Skips NULLs                                    |
| `SUM(col)`, `AVG(col)` | Total, mean                         | Skip NULLs (AVG divides by the non-NULL count) |
| `MIN(col)`, `MAX(col)` | Smallest, largest                   | Skip NULLs                                     |

```sql
SELECT COUNT(*) AS total_rows,
       COUNT(dept_id) AS rows_with_dept,
       COUNT(DISTINCT dept_id) AS distinct_depts
FROM employees;
```

Returns 14, 13 and 4. Sameer has no department, so `COUNT(dept_id)` is one lower than `COUNT(*)`.

```sql
SELECT SUM(salary) AS payroll, ROUND(AVG(salary)) AS avg_salary,
       MIN(salary) AS lowest, MAX(salary) AS highest
FROM employees;
```

Returns 1438000, 102714, 60000 and 180000.

### GROUP BY

```sql
SELECT dept_id, COUNT(*) AS headcount, ROUND(AVG(salary)) AS avg_salary
FROM employees
GROUP BY dept_id;
```

| dept\_id | headcount | avg\_salary |
| -------- | --------- | ----------- |
| NULL     | 1         | 65000       |
| 1        | 5         | 121000      |
| 2        | 4         | 98250       |
| 3        | 2         | 92500       |
| 4        | 2         | 95000       |

NULLs form a group of their own. The rule to remember: every column in SELECT must either appear in GROUP BY or sit inside an aggregate function. SQLite and MySQL (with `ONLY_FULL_GROUP_BY` off) let you break it and return an arbitrary value, which is a bug waiting to happen.

### WHERE vs HAVING

|                    | WHERE           | HAVING         |
| ------------------ | --------------- | -------------- |
| Filters            | Individual rows | Groups         |
| Runs               | Before GROUP BY | After GROUP BY |
| Can use aggregates | No              | Yes            |

```sql
-- Departments with at least 4 people -> Engineering (5) and Sales (4)
SELECT dept_id, COUNT(*) AS headcount
FROM employees
GROUP BY dept_id
HAVING COUNT(*) >= 4;

-- Both together: only people hired since 2020, then only departments averaging over 80000
SELECT dept_id, ROUND(AVG(salary)) AS avg_salary
FROM employees
WHERE hire_date >= '2020-01-01'
GROUP BY dept_id
HAVING AVG(salary) > 80000;       -- dept 1: 101667, dept 3: 92500
```

Filter rows with WHERE whenever you can; it shrinks the data before grouping and is cheaper than HAVING.

### More grouping examples

```sql
SELECT status, COUNT(*) AS orders FROM orders GROUP BY status ORDER BY orders DESC;
-- completed 19, shipped 2, pending 2, cancelled 1

SELECT strftime('%Y', order_date) AS yr, COUNT(*) AS orders
FROM orders GROUP BY yr;          -- 2025: 15, 2026: 9

SELECT order_id, SUM(quantity * unit_price) AS order_total
FROM order_items
GROUP BY order_id
ORDER BY order_total DESC, order_id LIMIT 5;
-- order 14 (63000), 16 (58000), then 3, 10 and 20 tied at 55000
```

To get the year from a date: `strftime('%Y', d)` in SQLite, `EXTRACT(YEAR FROM d)` in PostgreSQL, MySQL and Oracle, `YEAR(d)` in MySQL and SQL Server.

## 4. Joins

A join combines rows from two tables on a condition, usually primary key = foreign key; the join type decides what happens to rows that have no match.

| Join                      | Returns                                                                    | Typical use                                                        |
| ------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| INNER JOIN (or just JOIN) | Only rows that match on both sides                                         | Employees with their department                                    |
| LEFT JOIN                 | Every left row, plus matches from the right; NULLs where there is no match | All employees, even those without a department                     |
| RIGHT JOIN                | Mirror image of LEFT JOIN                                                  | Rarely used: swap the table order and use LEFT                     |
| FULL OUTER JOIN           | Every row from both sides; NULLs where there is no match                   | Finding what is unmatched on either side. Not available in MySQL   |
| CROSS JOIN                | Every combination of rows (Cartesian product)                              | Generating combinations, such as every customer with every product |
| Self join                 | A table joined to itself using two aliases                                 | An employee and their manager                                      |

### INNER and LEFT

```sql
SELECT e.first_name, d.dept_name
FROM employees e
INNER JOIN departments d ON e.dept_id = d.dept_id;
```

Returns 13 rows. Sameer (no department) disappears because NULL never matches, and Legal never appears because it has no employees.

```sql
SELECT e.first_name, d.dept_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.dept_id;
```

Returns all 14 employees; Sameer shows `NULL` as his department.

### The anti-join: rows with no match

LEFT JOIN, then keep only the rows where the right side came back NULL:

```sql
-- Departments with no employees -> Legal
SELECT d.dept_name
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id
WHERE e.emp_id IS NULL;

-- Customers who have never ordered -> Nikhil Rao, Sanya Mehta
SELECT c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;
```

Test a column from the right table that can never be NULL in a real match, normally its primary key.

### FULL OUTER JOIN

```sql
-- Everything unmatched on either side -> (Sameer, NULL) and (NULL, Legal)
SELECT e.first_name, d.dept_name
FROM employees e
FULL OUTER JOIN departments d ON e.dept_id = d.dept_id
WHERE e.emp_id IS NULL OR d.dept_id IS NULL;
```

The full join has 15 rows: 13 matches, Sameer, and Legal. MySQL has no FULL OUTER JOIN; combine `LEFT JOIN ... UNION ... RIGHT JOIN ...` instead.

### Self join

```sql
SELECT e.first_name AS employee, m.first_name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.emp_id;
```

The first rows: Asha has no manager (`NULL`), Rohan and Priya report to Asha, Karan and Neha report to Rohan. LEFT JOIN keeps the people with no manager; an INNER JOIN would drop them.

### Joining several tables

```sql
SELECT c.name, o.order_id, p.product_name, oi.quantity
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
JOIN products p     ON p.product_id  = oi.product_id
WHERE o.order_id <= 3;
```

Returns 5 rows: Aarav bought 10 Notebooks and 2 Pen Sets (order 1) and a Laptop (order 3); Diya bought Headphones and 5 Notebooks (order 2). Read joins left to right, one ON per join.

### ON vs WHERE in an outer join

A condition on the right-hand table behaves differently in ON and in WHERE.

```sql
-- Condition in ON: customers with no completed orders are kept, with a count of 0 -> 10 rows
SELECT c.name, COUNT(o.order_id) AS completed_orders
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id AND o.status = 'completed'
GROUP BY c.customer_id, c.name;

-- Condition in WHERE: the NULL rows are filtered out, so it behaves like an INNER JOIN -> 8 rows
SELECT c.name, COUNT(o.order_id) AS completed_orders
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.status = 'completed'
GROUP BY c.customer_id, c.name;
```

Rule: for a LEFT JOIN, conditions that describe the right table go in ON; conditions on the left table can go in WHERE.

### CROSS JOIN and join explosions

```sql
SELECT COUNT(*) FROM customers CROSS JOIN products;   -- 10 x 8 = 80
```

Joining on a non-unique column multiplies rows. If you join `orders` to two different one-to-many tables and then SUM, each value is counted several times. Aggregate each side in a subquery or CTE first, then join the results.

## 5. Subqueries, CTEs and set operations

A subquery is a SELECT nested inside another query; a CTE (the WITH clause) gives a subquery a name so a long query reads top to bottom; set operators stack the results of two queries.

| Subquery type | What it returns                                                     | Example                                                             |
| ------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Scalar        | A single value, usable wherever a value is                          | `salary > (SELECT AVG(salary) FROM employees)`                      |
| Multi-row     | A column of values, used with IN, ANY or ALL                        | `customer_id IN (SELECT customer_id FROM orders)`                   |
| Correlated    | Refers to the outer query, so it is re-evaluated for each outer row | `WHERE salary > (SELECT AVG(salary) ... WHERE dept_id = e.dept_id)` |
| Derived table | A result used in the FROM clause; needs an alias in most databases  | `FROM (SELECT ...) AS t`                                            |

```sql
-- Scalar: paid above the company average (about 102714) -> Asha, Vikram, Anil, Rohan, Priya, Rahul
SELECT first_name, salary FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- Multi-row: customers with a cancelled order -> Kavya Reddy
SELECT name FROM customers
WHERE customer_id IN (SELECT customer_id FROM orders WHERE status = 'cancelled');

-- Derived table: the highest department average -> 121000
SELECT MAX(avg_sal) AS highest_dept_avg
FROM (SELECT dept_id, AVG(salary) AS avg_sal FROM employees GROUP BY dept_id) AS t;
```

### EXISTS and the NOT IN trap

`EXISTS` asks only whether the subquery returns at least one row, and stops at the first match.

```sql
-- Customers with a pending order -> Aarav Sharma, Diya Patel
SELECT c.name FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o
              WHERE o.customer_id = c.customer_id AND o.status = 'pending');
```

`NOT IN` returns nothing at all if the subquery produces even one NULL, because `x NOT IN (..., NULL)` is never TRUE. This is a classic interview trap:

```sql
-- Returns 0 rows: employees.dept_id contains a NULL (Sameer)
SELECT dept_name FROM departments
WHERE dept_id NOT IN (SELECT dept_id FROM employees);

-- Correct, either way -> Legal
SELECT dept_name FROM departments
WHERE dept_id NOT IN (SELECT dept_id FROM employees WHERE dept_id IS NOT NULL);

SELECT d.dept_name FROM departments d
WHERE NOT EXISTS (SELECT 1 FROM employees e WHERE e.dept_id = d.dept_id);
```

Prefer `NOT EXISTS` (or a LEFT JOIN anti-join) over `NOT IN` whenever the column can be NULL.

### Correlated subquery

```sql
-- Earning more than their own department's average -> Asha, Vikram, Rahul, Anil
SELECT e.first_name, e.dept_id, e.salary
FROM employees e
WHERE e.salary > (SELECT AVG(salary) FROM employees WHERE dept_id = e.dept_id);
```

The inner query uses `e.dept_id` from the outer row, so it runs once per employee. Sameer is excluded because his department is NULL. A window function (section 7) or a join to a grouped CTE usually does the same job faster.

### CTEs

The same question as above, written with a CTE:

```sql
WITH dept_avg AS (
  SELECT dept_id, AVG(salary) AS avg_sal
  FROM employees
  GROUP BY dept_id
)
SELECT e.first_name, e.salary, ROUND(d.avg_sal) AS dept_avg
FROM employees e
JOIN dept_avg d ON d.dept_id = e.dept_id
WHERE e.salary > d.avg_sal;
```

Several CTEs can be chained, each able to use the ones before it:

```sql
WITH order_totals AS (
  SELECT o.customer_id, o.order_id, SUM(oi.quantity * oi.unit_price) AS total
  FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
  WHERE o.status <> 'cancelled'
  GROUP BY o.customer_id, o.order_id
),
customer_spend AS (
  SELECT customer_id, SUM(total) AS spend, COUNT(*) AS orders
  FROM order_totals GROUP BY customer_id
)
SELECT c.name, cs.orders, cs.spend
FROM customer_spend cs JOIN customers c ON c.customer_id = cs.customer_id
ORDER BY cs.spend DESC LIMIT 3;
```

Returns Aarav Sharma (6 orders, 127420), Ishaan Kapoor (4 orders, 112360) and Yash Malhotra (3 orders, 99000).

A CTE exists only for the one statement that follows it. It is mainly about readability, reuse within a query and recursion, not speed; whether it is computed once or inlined depends on the database.

### Recursive CTE

A recursive CTE has an anchor query, then a second query that joins back to the CTE itself, repeated until no new rows appear. It is the standard way to walk a hierarchy such as an org chart:

```sql
WITH RECURSIVE org AS (
  SELECT emp_id, first_name, manager_id, 0 AS level      -- anchor: start at Asha
  FROM employees WHERE emp_id = 1
  UNION ALL
  SELECT e.emp_id, e.first_name, e.manager_id, o.level + 1  -- recursive step
  FROM employees e JOIN org o ON e.manager_id = o.emp_id
)
SELECT level, first_name FROM org ORDER BY level, first_name;
```

Returns level 0: Asha; level 1: Priya, Rohan, Sameer; level 2: Karan, Neha. SQL Server omits the word `RECURSIVE`. Always make sure the recursion can terminate.

### Set operations

| Operator                     | Returns                                    | Duplicates                                           |
| ---------------------------- | ------------------------------------------ | ---------------------------------------------------- |
| `UNION`                      | Rows from either query                     | Removed                                              |
| `UNION ALL`                  | Rows from either query                     | Kept, and faster because it skips the de-duplication |
| `INTERSECT`                  | Rows in both queries                       | Removed                                              |
| `EXCEPT` (`MINUS` in Oracle) | Rows in the first query but not the second | Removed                                              |

Both queries need the same number of columns with compatible types; column names come from the first query, and ORDER BY goes once at the very end. MySQL supports INTERSECT and EXCEPT only from version 8.0.31.

```sql
SELECT city FROM customers UNION ALL SELECT location FROM departments;  -- 15 rows (10 + 5)
SELECT city FROM customers UNION     SELECT location FROM departments;  -- 7 rows, duplicates removed
SELECT city FROM customers INTERSECT SELECT location FROM departments;  -- Bengaluru, Delhi, Mumbai, Pune
SELECT city FROM customers EXCEPT    SELECT location FROM departments;  -- Ahmedabad, Hyderabad, Kolkata
```

## 6. Functions

Functions transform values row by row; CASE gives SQL its if/else, and the NULL-handling functions are the ones interviewers test most. Function names differ between databases, so the tables below show the main dialects.

### CASE

CASE checks conditions top to bottom, returns the result of the first one that is true, and returns NULL if nothing matches and there is no ELSE.

```sql
SELECT first_name, salary,
  CASE WHEN salary >= 120000 THEN 'High'
       WHEN salary >= 80000  THEN 'Mid'
       ELSE 'Low' END AS band
FROM employees;
```

Asha, Vikram, Anil, Rohan and Priya come out as High; Rahul (110000) is Mid.

CASE inside an aggregate (conditional aggregation) turns rows into columns, a pivot done by hand:

```sql
SELECT
  SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END) AS completed,   -- 19
  SUM(CASE WHEN status = 'pending'   THEN 1 ELSE 0 END) AS pending,     -- 2
  SUM(CASE WHEN status = 'shipped'   THEN 1 ELSE 0 END) AS shipped,     -- 2
  SUM(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END) AS cancelled    -- 1
FROM orders;
```

### NULL-handling functions

| Function            | Does                                    | Where                    |
| ------------------- | --------------------------------------- | ------------------------ |
| `COALESCE(a, b, c)` | Returns the first non-NULL argument     | Standard, every database |
| `NULLIF(a, b)`      | Returns NULL if a equals b, otherwise a | Standard                 |
| `IFNULL(a, b)`      | Two-argument COALESCE                   | MySQL, SQLite            |
| `ISNULL(a, b)`      | Two-argument COALESCE                   | SQL Server               |
| `NVL(a, b)`         | Two-argument COALESCE                   | Oracle                   |

```sql
-- Replace missing emails -> Tara Bose and Nikhil Rao show 'no email on file'
SELECT name, COALESCE(email, 'no email on file') AS contact FROM customers;

-- NULLIF avoids division by zero: the result is NULL instead of an error
SELECT total / NULLIF(item_count, 0) FROM some_table;
```

Other NULL facts: `NULL + 5` is NULL; aggregates ignore NULLs (except `COUNT(*)`); GROUP BY and DISTINCT treat all NULLs as one group.

### String functions

| Task              | SQLite, PostgreSQL, MySQL                                                 | SQL Server                 |
| ----------------- | ------------------------------------------------------------------------- | -------------------------- |
| Upper, lower case | `UPPER(s)`, `LOWER(s)`                                                    | Same                       |
| Length            | `LENGTH(s)`                                                               | `LEN(s)`                   |
| Substring         | `SUBSTR(s, start, len)` or `SUBSTRING(s, start, len)`                     | `SUBSTRING(s, start, len)` |
| Position of text  | `INSTR(s, sub)` (SQLite, MySQL), `POSITION(sub IN s)` (PostgreSQL, MySQL) | `CHARINDEX(sub, s)`        |
| Trim spaces       | `TRIM(s)`                                                                 | `TRIM(s)` (2017+)          |
| Replace           | `REPLACE(s, old, new)`                                                    | Same                       |

```sql
SELECT UPPER(last_name) AS last_name_up,
       LENGTH(email)    AS email_len,
       SUBSTR(email, 1, INSTR(email, '@') - 1) AS username,
       REPLACE(email, '@corp.com', '@newcorp.com') AS new_email
FROM employees WHERE emp_id = 1;
-- RAO, 17, asha.rao, asha.rao@newcorp.com
```

To join values from many rows into one string: `GROUP_CONCAT` (MySQL, SQLite) or `STRING_AGG` (PostgreSQL, SQL Server). In SQLite the separator is the second argument, `GROUP_CONCAT(first_name, ', ')`; in MySQL it is `GROUP_CONCAT(first_name SEPARATOR ', ')`.

### Date functions

| Task                 | SQLite                        | MySQL                        | PostgreSQL               | SQL Server                    |
| -------------------- | ----------------------------- | ---------------------------- | ------------------------ | ----------------------------- |
| Today                | `date('now')`                 | `CURDATE()`                  | `CURRENT_DATE`           | `CAST(GETDATE() AS DATE)`     |
| Year of a date       | `strftime('%Y', d)`           | `YEAR(d)`                    | `EXTRACT(YEAR FROM d)`   | `YEAR(d)`                     |
| Add 30 days          | `date(d, '+30 days')`         | `d + INTERVAL 30 DAY`        | `d + INTERVAL '30 days'` | `DATEADD(day, 30, d)`         |
| Days between a and b | `julianday(a) - julianday(b)` | `DATEDIFF(a, b)`             | `a - b` (for dates)      | `DATEDIFF(day, b, a)`         |
| First of the month   | `date(d, 'start of month')`   | `DATE_FORMAT(d, '%Y-%m-01')` | `DATE_TRUNC('month', d)` | `DATETRUNC(month, d)` (2022+) |

```sql
-- Hires per year
SELECT strftime('%Y', hire_date) AS hire_year, COUNT(*) AS hires
FROM employees GROUP BY hire_year ORDER BY hire_year;
-- 2016: 1, 2017: 1, 2018: 1, 2019: 2, 2020: 2, 2021: 2, 2022: 2, 2023: 1, 2024: 2
```

Interviewers rarely expect exact date syntax. Name the database you are assuming and describe the operation clearly. Dates stored as text sort correctly only in `YYYY-MM-DD` form.

### Numbers and type conversion

`CAST(expr AS type)` converts a value. The famous trap is integer division:

```sql
SELECT 7 / 2 AS int_division,            -- 3 in SQLite, PostgreSQL, SQL Server (MySQL gives 3.5)
       7 / 2.0 AS decimal_division,      -- 3.5
       CAST(7 AS REAL) / 2 AS cast_div,  -- 3.5
       7 % 2 AS remainder;               -- 1
```

Other numeric functions: `ROUND(x, n)`, `CEIL` or `CEILING`, `FLOOR`, `ABS`, and `MOD(a, b)` or `a % b`.

## 7. Window functions

A window function calculates across a set of rows related to the current row without collapsing them, so every row keeps its identity and gains an extra computed column. GROUP BY gives one row per group; a window function keeps all rows.

```sql
function() OVER (
  PARTITION BY column      -- optional: restart the calculation for each group
  ORDER BY column          -- optional: order within the window
  ROWS BETWEEN ... AND ... -- optional: which rows around the current one to include (the frame)
)
```

### ROW\_NUMBER, RANK, DENSE\_RANK

The three ranking functions differ only in how they treat ties. Engineering has a tie: Rohan and Priya both earn 120000.

```sql
SELECT first_name, salary,
  ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num,
  RANK()       OVER (ORDER BY salary DESC) AS rnk,
  DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rnk
FROM employees WHERE dept_id = 1;
```

| first\_name | salary | row\_num | rnk | dense\_rnk |
| ----------- | ------ | -------- | --- | ---------- |
| Asha        | 180000 | 1        | 1   | 1          |
| Rohan       | 120000 | 2        | 2   | 2          |
| Priya       | 120000 | 3        | 2   | 2          |
| Karan       | 95000  | 4        | 4   | 3          |
| Neha        | 90000  | 5        | 5   | 4          |

- `ROW_NUMBER` gives every row a unique number; ties are split arbitrarily (add a tie-breaker column to make it repeatable).
- `RANK` gives ties the same number and then skips: 1, 2, 2, 4.
- `DENSE_RANK` gives ties the same number and does not skip: 1, 2, 2, 3.

### Top N per group

Window functions cannot be used in WHERE, so rank in a subquery or CTE and filter outside it:

```sql
SELECT first_name, dept_id, salary, rnk FROM (
  SELECT first_name, dept_id, salary,
         DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk
  FROM employees WHERE dept_id IS NOT NULL
) AS ranked
WHERE rnk <= 2;
```

Returns the top two salary levels in each department. Engineering gives three people because Rohan and Priya tie for second; use ROW\_NUMBER instead if you need exactly two rows per group.

### Aggregates as window functions

Add `OVER (PARTITION BY ...)` to SUM, AVG, COUNT, MIN or MAX to see a group total next to every row:

```sql
SELECT first_name, dept_id, salary,
       ROUND(AVG(salary) OVER (PARTITION BY dept_id)) AS dept_avg,
       salary - ROUND(AVG(salary) OVER (PARTITION BY dept_id)) AS diff_from_avg
FROM employees WHERE dept_id IN (3, 4);
```

| first\_name | dept\_id | salary | dept\_avg | diff\_from\_avg |
| ----------- | -------- | ------ | --------- | --------------- |
| Rahul       | 3        | 110000 | 92500     | 17500           |
| Divya       | 3        | 75000  | 92500     | -17500          |
| Anil        | 4        | 130000 | 95000     | 35000           |
| Pooja       | 4        | 60000  | 95000     | -35000          |

### Running totals and moving averages

Adding ORDER BY inside OVER makes the aggregate cumulative. State the frame explicitly with ROWS; without it most databases default to a RANGE frame, which treats ties as one step.

```sql
WITH monthly AS (
  SELECT strftime('%Y-%m', o.order_date) AS month,
         SUM(oi.quantity * oi.unit_price) AS revenue
  FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
  WHERE o.status = 'completed'
  GROUP BY month
)
SELECT month, revenue,
  SUM(revenue) OVER (ORDER BY month ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total,
  ROUND(AVG(revenue) OVER (ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)) AS moving_avg_3m
FROM monthly;
```

| month   | revenue | running\_total | moving\_avg\_3m |
| ------- | ------- | -------------- | --------------- |
| 2025-01 | 2100    | 2100           | 2100            |
| 2025-02 | 3600    | 5700           | 2850            |
| 2025-03 | 71000   | 76700          | 25567           |
| 2025-05 | 28450   | 105150         | 34350           |
| 2025-06 | 33000   | 138150         | 44150           |

April 2025 has no completed orders, so it has no row; the moving average spans the previous three months that exist, not three calendar months.

### LAG and LEAD

`LAG(col, n)` reads the value from n rows before the current row, `LEAD(col, n)` from n rows after. Month-over-month change is the standard use:

```sql
WITH monthly AS ( ... same CTE as above ... )
SELECT month, revenue,
       LAG(revenue) OVER (ORDER BY month) AS prev_month,
       revenue - LAG(revenue) OVER (ORDER BY month) AS change,
       ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
             / LAG(revenue) OVER (ORDER BY month), 1) AS pct_change
FROM monthly;
```

| month   | revenue | prev\_month | change | pct\_change |
| ------- | ------- | ----------- | ------ | ----------- |
| 2025-01 | 2100    | NULL        | NULL   | NULL        |
| 2025-02 | 3600    | 2100        | 1500   | 71.4        |
| 2025-03 | 71000   | 3600        | 67400  | 1872.2      |
| 2025-05 | 28450   | 71000       | -42550 | -59.9       |

The first row has no previous value, so LAG returns NULL; pass a third argument to use a default instead, such as `LAG(revenue, 1, 0)`.

### Other window functions

| Function                              | Does                                                                                                                                     |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `NTILE(4)`                            | Splits the ordered rows into 4 buckets of near-equal size (quartiles); the 14 employees fall into groups of 4, 4, 3 and 3                |
| `FIRST_VALUE(col)`, `LAST_VALUE(col)` | First or last value in the frame. `LAST_VALUE` needs `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` to see the true last row |
| `COUNT(*) OVER ()`                    | Total row count repeated on every row, useful for percentages of the whole                                                               |

Order of evaluation: window functions run after WHERE, GROUP BY and HAVING, at the SELECT step. That is why they see only the rows that survived filtering and why you cannot filter on them in the same query level.

## 8. Changing data and schema

DML (INSERT, UPDATE, DELETE) changes rows and DDL (CREATE, ALTER, DROP) changes structure; when you are unsure, run either inside a transaction so you can roll back.

### INSERT

```sql
INSERT INTO departments (dept_id, dept_name, location) VALUES (6, 'Finance', 'Chennai');

-- Several rows at once; product_id is generated automatically
INSERT INTO products (product_name, category, price)
VALUES ('Mouse', 'Electronics', 800), ('Keyboard', 'Electronics', 1500);

-- Copy rows from a query
CREATE TABLE archived_orders AS SELECT * FROM orders WHERE status = 'cancelled';
INSERT INTO archived_orders SELECT * FROM orders WHERE status = 'pending';
```

Always list the target columns; an INSERT without a column list breaks as soon as someone adds a column. SQL Server writes the table-copy form as `SELECT ... INTO archived_orders FROM ...`.

### UPDATE and DELETE

```sql
UPDATE employees SET salary = salary * 1.10 WHERE dept_id = 4;   -- 2 rows: Anil 143000, Pooja 66000

UPDATE employees
SET salary = CASE WHEN salary < 70000 THEN salary + 5000 ELSE salary END
WHERE dept_id = 3;

-- Order 5 is the cancelled one. Delete its child rows first, then the order itself
DELETE FROM order_items WHERE order_id = 5;
DELETE FROM orders WHERE order_id = 5;
```

Without a WHERE clause, UPDATE and DELETE touch every row. A safe habit: write the WHERE as a SELECT first, check the rows it returns, then switch the keyword.

Foreign keys protect related rows:

```sql
DELETE FROM customers WHERE customer_id = 1;
-- Error: FOREIGN KEY constraint failed (orders still reference this customer)
```

The foreign key's `ON DELETE` rule decides what happens: `RESTRICT` or `NO ACTION` (the default) blocks the delete, `CASCADE` deletes the child rows too, `SET NULL` clears the reference.

### Upsert: insert or update

```sql
INSERT INTO products (product_id, product_name, category, price)
VALUES (6, 'Notebook', 'Stationery', 150)
ON CONFLICT (product_id) DO UPDATE SET price = excluded.price;   -- Notebook's price becomes 150
```

| Database                            | Upsert syntax                                                                                         |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------- |
| PostgreSQL, SQLite                  | `INSERT ... ON CONFLICT (key) DO UPDATE SET ...`                                                      |
| MySQL                               | `INSERT ... ON DUPLICATE KEY UPDATE ...`                                                              |
| SQL Server, Oracle (PostgreSQL 15+) | `MERGE INTO target USING source ON ... WHEN MATCHED THEN UPDATE ... WHEN NOT MATCHED THEN INSERT ...` |

### DDL

```sql
ALTER TABLE customers ADD COLUMN loyalty_points INTEGER NOT NULL DEFAULT 0;
ALTER TABLE customers DROP COLUMN loyalty_points;
ALTER TABLE customers RENAME COLUMN city TO home_city;
CREATE INDEX idx_orders_customer ON orders(customer_id);
DROP INDEX idx_orders_customer;
```

ALTER TABLE syntax varies more between databases than almost anything else (SQL Server writes `ADD loyalty_points INT`, with no COLUMN keyword), so say which database you are assuming.

### DELETE vs TRUNCATE vs DROP

|                        | DELETE                           | TRUNCATE                                                                    | DROP                                       |
| ---------------------- | -------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------ |
| Category               | DML                              | DDL                                                                         | DDL                                        |
| Removes                | The rows you select, or all rows | All rows, keeps the table                                                   | The table itself: data, structure, indexes |
| WHERE clause           | Yes                              | No                                                                          | No                                         |
| Rollback               | Yes, inside a transaction        | PostgreSQL and SQL Server: yes. MySQL and Oracle: no, it commits implicitly | Same split as TRUNCATE                     |
| Speed on a big table   | Slow, logs each row              | Fast                                                                        | Fast                                       |
| Row-level triggers     | Fire                             | Do not fire                                                                 | Not applicable                             |
| Auto-increment counter | Kept                             | Usually reset                                                               | Gone with the table                        |

SQLite has no TRUNCATE; use `DELETE FROM table_name` there.

### Views

A view is a saved query that you use like a table. A regular view stores no data; it runs the query each time.

```sql
CREATE VIEW v_order_totals AS
SELECT o.order_id, o.customer_id, o.order_date, SUM(oi.quantity * oi.unit_price) AS total
FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY o.order_id, o.customer_id, o.order_date;

SELECT * FROM v_order_totals WHERE total > 60000;   -- order 14, total 63000
```

Views simplify repeated joins, hide columns from some users and give a stable interface when tables change. A materialized view stores its result and must be refreshed (PostgreSQL, Oracle; SQL Server calls its version an indexed view; MySQL and SQLite have none).

## 9. Advanced concepts

These are the topics where a "strong SQL background" is tested through definitions and trade-offs rather than syntax: indexes, query plans, normalization, transactions and isolation.

### Indexes

An index is a sorted structure (usually a B-tree) on one or more columns that lets the database find rows without scanning the whole table. The price is extra storage and slower INSERT, UPDATE and DELETE, because every index must be maintained.

| Index type                | What it is                                                                                                                                                                                                          |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Clustered                 | Defines the physical order of the table's rows, so there is only one per table. The primary key in SQL Server (by default) and MySQL InnoDB. PostgreSQL stores rows in a heap, so all its indexes are non-clustered |
| Non-clustered (secondary) | A separate structure with pointers back to the rows; a table can have many                                                                                                                                          |
| Unique                    | An index that also enforces uniqueness                                                                                                                                                                              |
| Composite                 | An index on several columns, usable only from the leftmost column onwards                                                                                                                                           |
| Covering                  | An index holding every column a query needs, so the table itself is never read                                                                                                                                      |

You read the database's plan to see whether an index is used (`EXPLAIN` in MySQL and PostgreSQL, `EXPLAIN QUERY PLAN` in SQLite, the execution plan in SQL Server; `EXPLAIN ANALYZE` in PostgreSQL also runs the query and times it). The plans below come from SQLite:

```sql
EXPLAIN QUERY PLAN SELECT * FROM orders WHERE customer_id = 1;
-- SCAN orders                                                  (reads every row)

CREATE INDEX idx_orders_customer ON orders(customer_id);
EXPLAIN QUERY PLAN SELECT * FROM orders WHERE customer_id = 1;
-- SEARCH orders USING INDEX idx_orders_customer (customer_id=?)
```

Cases where an index exists but is not used, with the plans SQLite reported (the first four hold in every major database):

| Query                                                              | Plan                          | Why                                                                                                                                                                                                                                       |
| ------------------------------------------------------------------ | ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `WHERE customer_id + 0 = 1`                                        | SCAN                          | A calculation on the indexed column hides it from the index                                                                                                                                                                               |
| `WHERE UPPER(name) = 'ZOYA KHAN'`                                  | SCAN                          | A function on the indexed column. Rewrite the condition, or create an expression index                                                                                                                                                    |
| `WHERE name LIKE '%Khan'`                                          | SCAN                          | A leading wildcard cannot use a sorted index. A trailing wildcard (`LIKE 'Zoya%'`) can in most databases, but not in SQLite's default case-insensitive LIKE; the equivalent range, `name >= 'Zoya' AND name < 'Zoyb'`, does use the index |
| `WHERE salary > 100000` with an index on `(dept_id, salary)`       | SCAN                          | Leftmost-prefix rule: the index starts with dept\_id, which the query ignores                                                                                                                                                             |
| `WHERE dept_id = 1 AND salary > 100000` with the same index        | SEARCH using the index        | Both columns used, in order                                                                                                                                                                                                               |
| `SELECT dept_id, salary ... WHERE dept_id = 1` with the same index | SEARCH using a COVERING INDEX | The index holds both columns, so the table is skipped                                                                                                                                                                                     |

Other reasons an optimizer ignores an index: the column has very few distinct values (low selectivity), the comparison forces a type conversion, or the table is so small that scanning is cheaper. Rule of thumb: index the columns you filter, join and sort on (including foreign keys), and do not over-index tables that are written to heavily.

### Normalization

Normalization organises tables to remove redundancy, so each fact is stored once.

| Form | Rule                                                          | Violation example                                                                        |
| ---- | ------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| 1NF  | Every column holds a single atomic value; no repeating groups | A `phones` column containing `"98100, 98200"`                                            |
| 2NF  | 1NF, and every non-key column depends on the whole key        | In a table keyed by (order\_id, product\_id), `product_name` depends only on product\_id |
| 3NF  | 2NF, and no non-key column depends on another non-key column  | `customer_city` stored in orders because it depends on `customer_id`, not on the order   |
| BCNF | Every determinant is a candidate key (a stricter 3NF)         | A non-key column that determines part of the key                                         |

The practice database is what you get by normalizing one flat sheet of (order, customer, product, quantity, price) columns into customers, products, orders and order\_items. Denormalization is the deliberate reverse, adding redundancy to make reads faster (reporting, analytics), accepting more complex writes and a risk of inconsistent copies.

### Transactions and ACID

A transaction is a group of statements that succeed or fail as one unit.

| Property    | Meaning                                                                                                   |
| ----------- | --------------------------------------------------------------------------------------------------------- |
| Atomicity   | All or nothing: if any statement fails, everything is rolled back                                         |
| Consistency | A transaction moves the database from one valid state to another; constraints always hold                 |
| Isolation   | Concurrent transactions do not see each other's uncommitted work (to a degree set by the isolation level) |
| Durability  | Once committed, the data survives a crash (the write-ahead log makes this possible)                       |

```sql
BEGIN;
UPDATE products SET price = 1 WHERE product_id = 1;
SELECT price FROM products WHERE product_id = 1;   -- 1: visible inside this transaction only
ROLLBACK;
SELECT price FROM products WHERE product_id = 1;   -- 55000: the change never happened
```

The classic example is a bank transfer: debit one account, credit another, and COMMIT only if both succeed. `SAVEPOINT` marks a point inside a transaction you can roll back to. In MySQL, PostgreSQL and SQL Server each statement commits on its own (autocommit) unless you open a transaction.

### Isolation levels

Three anomalies can happen when transactions overlap:

- **Dirty read:** you read another transaction's data before it commits, and it may still roll back.
- **Non-repeatable read:** you read the same row twice in one transaction and get different values, because someone committed an update in between.
- **Phantom read:** you run the same query twice and get different sets of rows, because someone inserted or deleted matching rows in between.

| Isolation level  | Dirty read | Non-repeatable read | Phantom read                                                                |
| ---------------- | ---------- | ------------------- | --------------------------------------------------------------------------- |
| Read Uncommitted | Possible   | Possible            | Possible                                                                    |
| Read Committed   | Prevented  | Possible            | Possible                                                                    |
| Repeatable Read  | Prevented  | Prevented           | Possible by the standard (largely prevented in MySQL InnoDB and PostgreSQL) |
| Serializable     | Prevented  | Prevented           | Prevented                                                                   |

PostgreSQL, SQL Server and Oracle default to Read Committed; MySQL InnoDB defaults to Repeatable Read. Higher isolation means fewer anomalies but more locking, waiting and aborted transactions.

### Locks and deadlocks

A shared lock allows other readers; an exclusive lock, taken by writes, blocks everyone else on that row or table. A deadlock happens when two transactions each hold a lock the other needs; the database detects it and aborts one (the victim). Prevent deadlocks by touching rows in a consistent order and keeping transactions short. Optimistic concurrency (a version column checked at update time) assumes conflicts are rare; pessimistic locking (`SELECT ... FOR UPDATE`) locks the rows up front. MVCC, used by PostgreSQL, MySQL InnoDB and Oracle, lets readers see a consistent snapshot without blocking writers.

### Programmable objects

| Object           | What it is                                                                                                                                 |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Stored procedure | A named, saved routine with parameters that can run many statements, including DML; called with `CALL` or `EXEC`, not inside a SELECT      |
| Function (UDF)   | A routine that returns a value or table and can be used inside a query; normally should not change data                                    |
| Trigger          | Code that runs automatically before or after an INSERT, UPDATE or DELETE on a table; good for auditing, but hidden logic that slows writes |
| Cursor           | Processes a result set one row at a time; usually slow, so prefer set-based SQL                                                            |
| Temporary table  | A table that lives for the session, can be indexed and reused across statements; a CTE lives for one statement only                        |

### Query performance checklist

- Select only the columns you need instead of `SELECT *`.
- Keep conditions index-friendly: write `order_date >= '2026-01-01' AND order_date < '2027-01-01'` rather than `strftime('%Y', order_date) = '2026'`.
- Index foreign keys and join columns.
- Use `EXISTS` or a join for large membership tests, and avoid `NOT IN` on nullable columns.
- Use `UNION ALL` instead of `UNION` when duplicates are impossible or acceptable.
- Page large results with keyset pagination (`WHERE id > last_seen_id ORDER BY id LIMIT 20`) instead of a big OFFSET, which still reads and discards all the skipped rows.
- Read the query plan before guessing, and avoid running one query per row from application code (the N+1 problem, section 11).

### OLTP and OLAP

|         | OLTP                                                | OLAP                                              |
| ------- | --------------------------------------------------- | ------------------------------------------------- |
| Purpose | Day-to-day transactions: orders, payments, sign-ups | Analysis and reporting across large history       |
| Queries | Many short reads and writes touching few rows       | Fewer, heavy queries scanning many rows           |
| Design  | Normalized, row-oriented                            | Often denormalized (star schema), column-oriented |
| Example | The application database                            | A data warehouse                                  |

## 10. Classic interview query patterns

Most SQL interview questions are variations on about a dozen patterns. Each one below was run on the practice database, and the result is stated. Say your approach out loud before you type, name the edge cases (ties, NULLs, empty groups), and offer a second solution if you have one.

### 1. Nth highest salary

The second highest salary is 150000 (Vikram). Three ways to get it:

```sql
-- A: subquery
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- B: DISTINCT with OFFSET (skip the highest, take the next)
SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;

-- C: DENSE_RANK, which generalises to any N (here N = 3 gives 130000)
SELECT DISTINCT salary FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS r FROM employees
) AS t WHERE r = 3;
```

Use DENSE\_RANK rather than ROW\_NUMBER, so that two people with the same salary do not consume two ranks. Mention what should happen when there is no Nth value (the query returns no rows, which you can wrap with `COALESCE` or a scalar subquery to return NULL).

### 2. Top earner in each department

```sql
SELECT d.dept_name, e.first_name, e.salary FROM (
  SELECT first_name, dept_id, salary,
         RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS r
  FROM employees
) e JOIN departments d ON d.dept_id = e.dept_id
WHERE e.r = 1;
```

Engineering: Asha (180000); HR: Anil (130000); Marketing: Rahul (110000); Sales: Vikram (150000). RANK keeps ties; ROW\_NUMBER would return exactly one person per department.

### 3. Find and remove duplicates

```sql
-- Which cities have more than one customer? -> Mumbai 3, Delhi 2
SELECT city, COUNT(*) AS customers
FROM customers GROUP BY city HAVING COUNT(*) > 1;

-- Delete duplicate rows, keeping the lowest id in each group
DELETE FROM signups
WHERE id NOT IN (SELECT MIN(id) FROM signups GROUP BY email);
```

The `signups` table is not in the practice database. I tested the delete on a six-row table with three copies of one email and two of another: it kept ids 1, 2 and 4. The window-function version (`ROW_NUMBER() OVER (PARTITION BY email ORDER BY id)` and delete where the number is above 1) gives the same result.

### 4. Employees earning more than their manager

```sql
SELECT e.first_name AS employee, e.salary, m.first_name AS manager, m.salary AS manager_salary
FROM employees e
JOIN employees m ON e.manager_id = m.emp_id
WHERE e.salary > m.salary;
```

Returns one row: Arjun (88000) reports to Sneha (85000). A self join compares an employee row to the manager row.

### 5. Count per group, including groups with zero

```sql
SELECT d.dept_name, COUNT(e.emp_id) AS headcount
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.dept_id
GROUP BY d.dept_id, d.dept_name;
```

Engineering 5, Sales 4, HR 2, Marketing 2, Legal 0. Two details matter: start from the table that must be fully listed (`departments`), and count a column from the right-hand table. `COUNT(*)` would report Legal as 1, because the LEFT JOIN produces one row of NULLs for it.

### 6. Rows with no match

```sql
-- Products that have never been ordered -> Webcam
SELECT p.product_name
FROM products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
WHERE oi.order_item_id IS NULL;
```

The same result comes from `NOT EXISTS`. Both are safer than `NOT IN` when NULLs are possible.

### 7. Customers active in two different periods

```sql
SELECT customer_id
FROM orders
GROUP BY customer_id
HAVING COUNT(DISTINCT strftime('%Y', order_date)) = 2;
```

Returns customers 1, 2, 3, 4, 6 and 7 (Aarav, Diya, Ishaan, Kavya, Tara, Yash). Rohit (5) ordered only in 2025 and Zoya (8) only in 2026. `COUNT(DISTINCT ...)` in HAVING is the compact way to say "in both"; an `INTERSECT` of two queries also works.

### 8. Turning rows into columns (pivot)

```sql
SELECT strftime('%Y', order_date) AS yr,
  SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END) AS completed,
  SUM(CASE WHEN status = 'pending'   THEN 1 ELSE 0 END) AS pending,
  SUM(CASE WHEN status = 'shipped'   THEN 1 ELSE 0 END) AS shipped,
  SUM(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END) AS cancelled
FROM orders GROUP BY yr;
```

| yr   | completed | pending | shipped | cancelled |
| ---- | --------- | ------- | ------- | --------- |
| 2025 | 14        | 0       | 0       | 1         |
| 2026 | 5         | 2       | 2       | 0         |

### 9. Most expensive item in each category

```sql
SELECT category, product_name, price FROM (
  SELECT category, product_name, price,
         ROW_NUMBER() OVER (PARTITION BY category ORDER BY price DESC) AS rn
  FROM products
) AS t WHERE rn = 1;
```

Electronics: Laptop (55000); Furniture: Standing Desk (22000); Stationery: Pen Set (450).

### 10. Above-average spenders

```sql
SELECT c.name, SUM(oi.quantity * oi.unit_price) AS spend
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id   = o.order_id
WHERE o.status <> 'cancelled'
GROUP BY c.customer_id, c.name
HAVING SUM(oi.quantity * oi.unit_price) > (
  SELECT AVG(t) FROM (
    SELECT SUM(oi2.quantity * oi2.unit_price) AS t
    FROM orders o2 JOIN order_items oi2 ON oi2.order_id = o2.order_id
    WHERE o2.status <> 'cancelled'
    GROUP BY o2.customer_id) AS per_customer);
```

Returns Aarav Sharma (127420), Ishaan Kapoor (112360) and Yash Malhotra (99000). The pattern is a HAVING compared against a subquery that aggregates one level higher.

### 11. Time between consecutive events

```sql
SELECT o.order_date,
       LAG(o.order_date) OVER (ORDER BY o.order_date) AS previous_order,
       CAST(julianday(o.order_date)
            - julianday(LAG(o.order_date) OVER (ORDER BY o.order_date)) AS INT) AS days_since_previous
FROM orders o WHERE o.customer_id = 1;
```

For Aarav (customer 1) the gaps are 49, 58, 130, 189 and 246 days. Use `PARTITION BY customer_id` to do it for every customer at once.

### 12. Percentage of total

```sql
SELECT p.category,
       ROUND(100.0 * SUM(oi.quantity * oi.unit_price)
             / SUM(SUM(oi.quantity * oi.unit_price)) OVER (), 1) AS pct_of_revenue
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
JOIN orders o   ON o.order_id   = oi.order_id
WHERE o.status = 'completed'
GROUP BY p.category;
```

Electronics 74.7%, Furniture 23.4%, Stationery 1.9% of completed-order revenue. The inner `SUM` is the group total; the outer `SUM(...) OVER ()` adds the groups up.

### 13. Median

Most databases have no simple MEDIAN function (Oracle and PostgreSQL offer `PERCENTILE_CONT`), so the portable answer uses ROW\_NUMBER:

```sql
SELECT AVG(salary) AS median_salary FROM (
  SELECT salary,
         ROW_NUMBER() OVER (ORDER BY salary) AS rn,
         COUNT(*) OVER () AS cnt
  FROM employees
) AS t
WHERE rn IN ((cnt + 1) / 2, (cnt + 2) / 2);
```

With 14 employees the middle rows are the 7th and 8th (90000 and 95000), so the median is 92500. With an odd count both expressions point at the same row.

## 11. JavaScript and SQL

For a JavaScript-heavy role, expect questions on how application code talks to the database: parameterized queries, injection, transactions, pooling, N+1 queries, pagination and type quirks. The snippets use node-postgres (`pg`) syntax; mysql2, better-sqlite3 and Node's built-in `node:sqlite` use `?` placeholders instead of `$1`. I ran the injection, parameter, transaction, N+1 and pagination logic against the practice database with Node's built-in SQLite driver; the `pg` snippets themselves were not run against a Postgres server.

### SQL injection

SQL injection happens when user input becomes part of the SQL text, so the input can change what the query does.

```js
// UNSAFE: the input is pasted into the SQL string
const name = req.query.name;                 // x' OR '1'='1
const sql = `SELECT name FROM customers WHERE name = '${name}'`;
// SELECT name FROM customers WHERE name = 'x' OR '1'='1'   -> returned all 10 customers

// SAFE: the value travels separately from the SQL text
const { rows } = await pool.query(
  'SELECT name FROM customers WHERE name = $1',   // mysql2, better-sqlite3: WHERE name = ?
  [name]
);                                                // same input -> 0 rows
```

A parameterized (prepared) query sends the statement and the values separately, so a value can never be interpreted as SQL. Three things to add:

- Parameters replace values only. Table names, column names, `ORDER BY` direction and keywords cannot be parameters, so map user input to a fixed whitelist (`const dir = sort === 'desc' ? 'DESC' : 'ASC'`).
- For an `IN` list, generate one placeholder per value (`$1, $2, $3`), or in PostgreSQL use `WHERE id = ANY($1)` with an array.
- ORMs and query builders parameterize by default, but their raw-query escape hatches (`sequelize.query`, `prisma.$queryRawUnsafe`) are as dangerous as string concatenation. Also connect with a least-privilege database user and never return raw database errors to clients.

### Connection pooling

Opening a database connection is slow, so applications keep a pool of open connections and lend them out.

```js
const pool = new Pool({ max: 10 });
const { rows } = await pool.query('SELECT 1');   // borrows a connection and returns it automatically
```

Too small a pool makes requests queue; too large a pool overloads the database. A transaction needs one connection held for its whole duration, so it uses `pool.connect()` instead of `pool.query()`.

### Transactions in Node

```js
const client = await pool.connect();
try {
  await client.query('BEGIN');
  await client.query('UPDATE accounts SET balance = balance - $1 WHERE id = $2', [amount, fromId]);
  await client.query('UPDATE accounts SET balance = balance + $1 WHERE id = $2', [amount, toId]);
  await client.query('COMMIT');
} catch (err) {
  await client.query('ROLLBACK');
  throw err;
} finally {
  client.release();      // always give the connection back, even on error
}
```

Run every statement of the transaction on the same `client`; `pool.query` would pick a different connection and fall outside it. In my test with the practice database (updating two product prices), an error between the two updates left both prices unchanged after the rollback, and the success path committed both.

### async/await and parallel queries

- `await` queries one after another when a later query needs an earlier result.
- Use `Promise.all([q1, q2])` for independent queries: two 100 ms waits took about 100 ms in parallel and about 200 ms in sequence. With a pool, each query runs on its own connection, so this is not a single transaction.
- Wrap awaits in `try/catch`; an unhandled promise rejection crashes modern Node versions.

### The N+1 problem

N+1 means one query to fetch a list, then one more query for each item in it.

```js
// N+1: 1 query for the customers + 1 per customer = 11 queries for 10 customers
const customers = (await pool.query('SELECT customer_id, name FROM customers')).rows;
for (const c of customers) {
  const r = await pool.query('SELECT COUNT(*) FROM orders WHERE customer_id = $1', [c.customer_id]);
  c.orders = Number(r.rows[0].count);
}

// Fix: one query
SELECT c.customer_id, c.name, COUNT(o.order_id) AS orders
FROM customers c LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.customer_id, c.name;
```

I measured 11 queries against 1, with identical results. ORMs cause N+1 through lazy loading; the fixes are eager loading (`include` in Sequelize and Prisma), a join, `WHERE id = ANY($1)` to batch the lookups, or DataLoader-style batching in GraphQL.

### Pagination

`LIMIT/OFFSET` is simple, but the database still reads and discards every skipped row, so deep pages get slow, and rows inserted meanwhile shift the pages. Keyset (cursor) pagination continues from the last row seen:

```js
const { rows } = await pool.query(
  'SELECT order_id, order_date FROM orders WHERE order_id > $1 ORDER BY order_id LIMIT 5',
  [lastSeenId]
);
```

On the practice database, page 1 returned orders 1 to 5 and the next call with `lastSeenId = 5` returned 6 to 10. The sort column must be indexed and unique; to sort by a non-unique column such as `order_date`, use the pair `(order_date, order_id)` as the cursor.

### Data-type gotchas between SQL and JavaScript

| Gotcha                                 | What happens                                                                                                                                | What to do                                                                          |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Money as floating point                | `0.1 + 0.2` is `0.30000000000000004`                                                                                                        | Store integer minor units (paise, cents) or DECIMAL, and do the arithmetic in SQL   |
| BIGINT, NUMERIC and `COUNT(*)` in `pg` | Returned as strings, because JavaScript numbers are exact only up to 9007199254740991 (and `9007199254740993 === 9007199254740992` is true) | Convert on purpose: `Number()` when small, `BigInt` or a decimal library when large |
| Dates and time zones                   | A JS `Date` is a UTC instant; mixing DATE, TIMESTAMP and TIMESTAMPTZ shifts days around midnight                                            | Store UTC (TIMESTAMPTZ) and convert only for display                                |
| NULL                                   | Arrives as `null`; `WHERE col = $1` with a null never matches                                                                               | Branch to `IS NULL`, or use `IS NOT DISTINCT FROM` in PostgreSQL                    |
| Naming                                 | `snake_case` columns against `camelCase` properties                                                                                         | Alias in SQL or map in the ORM                                                      |

### Raw SQL, query builder or ORM

| Approach              | Examples                   | Strength                                          | Watch out for                                                               |
| --------------------- | -------------------------- | ------------------------------------------------- | --------------------------------------------------------------------------- |
| Raw SQL with a driver | `pg`, `mysql2`             | Full control; best for complex reports and tuning | Manual mapping; injection discipline is entirely yours                      |
| Query builder         | Knex                       | Composable queries, dynamic filters, migrations   | You still need to know the SQL it generates                                 |
| ORM                   | Prisma, Sequelize, TypeORM | Fast CRUD, models, type safety, migrations        | N+1 queries and inefficient generated SQL; drop to raw SQL for hard queries |

Migrations are versioned, repeatable schema changes (Knex, Prisma Migrate, Flyway) that keep every environment's schema in step with the code.

## 12. Rapid-fire definitions

Short answers to the questions that come up most often. Cover the right-hand column and say each answer aloud in one or two sentences; that is the length an interviewer wants.

### A versus B

| Question                           | Short answer                                                                                                                                                       |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| DELETE vs TRUNCATE vs DROP         | DELETE removes chosen rows (DML, can be rolled back, fires triggers). TRUNCATE removes all rows quickly and keeps the table. DROP removes the table itself         |
| WHERE vs HAVING                    | WHERE filters rows before grouping; HAVING filters groups after aggregation                                                                                        |
| Primary key vs unique key          | A table has one primary key, never NULL. It can have many unique keys, which allow NULL (how many depends on the database)                                         |
| Primary key vs foreign key         | A primary key identifies rows in its own table; a foreign key refers to a primary key in another table and enforces referential integrity                          |
| INNER vs LEFT JOIN                 | INNER keeps only matching rows; LEFT keeps every left row and fills NULLs where the right side has no match                                                        |
| UNION vs UNION ALL                 | UNION removes duplicates; UNION ALL keeps them and is faster                                                                                                       |
| RANK vs DENSE\_RANK vs ROW\_NUMBER | Ties share a rank and leave a gap (RANK), share a rank with no gap (DENSE\_RANK), or are split into unique numbers (ROW\_NUMBER)                                   |
| COUNT(\*) vs COUNT(col)            | COUNT(\*) counts rows; COUNT(col) counts non-NULL values; COUNT(DISTINCT col) counts different non-NULL values                                                     |
| IN vs EXISTS                       | IN compares against a list of values; EXISTS checks whether the subquery returns any row and stops at the first. NOT IN misbehaves with NULLs, NOT EXISTS does not |
| CHAR vs VARCHAR                    | CHAR is fixed length and padded; VARCHAR stores only the characters used                                                                                           |
| Clustered vs non-clustered index   | Clustered defines the physical row order, one per table. Non-clustered is a separate structure pointing to rows, many allowed                                      |
| View vs materialized view          | A view stores the query and runs it each time; a materialized view stores the result and must be refreshed                                                         |
| Stored procedure vs function       | A procedure runs statements, including DML, and is called with CALL or EXEC. A function returns a value and can be used inside a query                             |
| CTE vs subquery vs temp table      | A CTE is named and lasts one statement (and can recurse); a subquery is inline; a temp table lasts the session and can be indexed                                  |
| Candidate key vs super key         | A super key is any set of columns that is unique; a candidate key is a minimal one                                                                                 |
| Self join vs cross join            | A self join joins a table to itself through aliases; a cross join pairs every row with every row (m times n)                                                       |
| Surrogate vs natural key           | A surrogate key is a generated id with no meaning; a natural key is a real-world unique value such as a passport number                                            |
| OLTP vs OLAP                       | OLTP is many small transactions on normalized data; OLAP is heavy analysis over large, often denormalized history                                                  |

### One-line definitions

| Question                                    | Short answer                                                                                                                                             |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| What is SQL?                                | A declarative language for defining, querying and managing data in relational databases                                                                  |
| What are DQL, DML, DDL, DCL, TCL?           | Query (SELECT); manipulation (INSERT, UPDATE, DELETE); definition (CREATE, ALTER, DROP); control (GRANT, REVOKE); transaction control (COMMIT, ROLLBACK) |
| What is NULL? Is NULL = NULL true?          | NULL means unknown or missing. Any comparison with it gives UNKNOWN, so test with IS NULL                                                                |
| What is a constraint?                       | A rule the database enforces on every write: NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, CHECK, DEFAULT                                                  |
| What is referential integrity?              | Every foreign key value must match an existing primary key value (or be NULL)                                                                            |
| What is a schema?                           | The structure of a database: tables, columns, types and relationships; in some databases also a namespace for objects                                    |
| What is an alias?                           | A temporary name for a column or table within one query, set with AS                                                                                     |
| What is a window function?                  | A calculation across related rows that keeps every row: `func() OVER (PARTITION BY ... ORDER BY ...)`                                                    |
| What is an index, and its downside?         | A sorted structure that speeds up lookups; it costs storage and slows INSERT, UPDATE and DELETE                                                          |
| What is a transaction? What is ACID?        | A group of statements that succeed or fail together. Atomicity, Consistency, Isolation, Durability                                                       |
| What are the isolation levels?              | Read Uncommitted, Read Committed, Repeatable Read, Serializable. Higher means fewer anomalies and more locking                                           |
| What is a deadlock?                         | Two transactions each waiting for a lock the other holds; the database aborts one of them                                                                |
| What is normalization?                      | Organising tables to remove redundancy (1NF, 2NF, 3NF, BCNF); denormalization adds redundancy back for read speed                                        |
| What is a trigger?                          | Code that runs automatically before or after an INSERT, UPDATE or DELETE on a table                                                                      |
| What is a cursor?                           | A way to process a result set one row at a time; slow, so prefer set-based SQL                                                                           |
| What is SQL injection?                      | An attack where user input changes the SQL text; prevented with parameterized queries                                                                    |
| What does EXPLAIN do?                       | Shows the execution plan the optimizer chose: scan or index, join order, estimated cost                                                                  |
| Is row order guaranteed without ORDER BY?   | No. Without ORDER BY the order is undefined, even if it looks stable                                                                                     |
| Can a table have more than one primary key? | No, one primary key (which can be composite), but any number of unique constraints                                                                       |

### Practical questions

| Question                                             | Short answer                                                                                                                                                                                                                     |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| How would you optimize a slow query?                 | Read the plan with EXPLAIN, add or fix an index on filter, join and sort columns, filter early, select only needed columns, avoid functions on indexed columns, and replace correlated subqueries with joins or window functions |
| Join or subquery: which is faster?                   | Often the same, because optimizers rewrite them. Correlated subqueries can be slow on large tables, so measure with EXPLAIN                                                                                                      |
| How do you find duplicates?                          | GROUP BY the columns, HAVING COUNT(\*) > 1 (section 10, pattern 3)                                                                                                                                                               |
| How do you get the Nth highest value?                | DENSE\_RANK in a subquery, filtered to rank N (section 10, pattern 1)                                                                                                                                                            |
| How do you list rows with no match in another table? | LEFT JOIN with IS NULL on the right key, or NOT EXISTS (section 4)                                                                                                                                                               |
| How do you make a query safe from injection in Node? | Pass values as parameters (`$1` or `?`), whitelist identifiers, use a least-privilege user (section 11)                                                                                                                          |

## 13. Final checklist

Tick these off on Monday morning. If you are short on time, cover them in this order: joins, GROUP BY and HAVING, subqueries and CTEs, window functions, indexes, transactions.

### Explain out loud

- [ ] The logical order of execution: FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY, LIMIT
- [ ] WHERE vs HAVING, DELETE vs TRUNCATE vs DROP, UNION vs UNION ALL
- [ ] INNER, LEFT, RIGHT, FULL and CROSS joins, and the LEFT JOIN anti-join
- [ ] Why NOT IN returns nothing when the subquery contains a NULL
- [ ] RANK vs DENSE\_RANK vs ROW\_NUMBER
- [ ] ACID, and the isolation levels with dirty, non-repeatable and phantom reads
- [ ] What an index is, clustered vs non-clustered, and when an index is not used
- [ ] 1NF, 2NF and 3NF in one sentence each
- [ ] SQL injection and parameterized queries, the N+1 problem, keyset pagination

### Write from memory

- [ ] Headcount per department, including departments with no employees
- [ ] Second and Nth highest salary
- [ ] Top earner in each department
- [ ] Find duplicates, then delete them
- [ ] Customers who have never ordered
- [ ] Employees who earn more than their manager (self join)
- [ ] Above-average rows with a subquery, and again with a window function
- [ ] Running total and month-over-month change
- [ ] A pivot with CASE inside SUM

### During the interview

- [ ] Ask which database it is, and whether ties and NULLs matter
- [ ] Say your approach first, then build the query in steps: join, filter, group, then rank or limit
- [ ] Check the edge cases: empty groups, NULLs, ties, duplicates
- [ ] When asked about performance, mention indexes, `EXPLAIN` and avoiding functions on indexed columns
- [ ] If you forget exact syntax, state the logic and name the function you would look up; interviewers mark the thinking
