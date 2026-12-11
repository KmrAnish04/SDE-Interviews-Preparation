Think of SQL like managing a **house or office database**.

You have data stored in tables. Sometimes you want to read it, sometimes modify it, sometimes change the table structure, and sometimes control access.

That's exactly why SQL commands are divided into 5 categories.

## **1. DQL – Data Query Language**

Read data

**Meaning:** I just want to see or fetch data. Don't change anything.

Imagine opening a register and reading someone's details.

Command:

\- `SELECT`

Example:

```
SELECT * FROM employees;

SELECT name, salary
FROM employees
WHERE salary > 50000;
```

**Remember:** DQL = Dekho (देखो) → Just look at the data.

## **2. DML – Data Manipulation Language**

Change data

**Meaning:** I want to modify the actual data inside a table.

Imagine changing someone's salary, adding a new employee, or removing an employee's record.

Commands:

- `INSERT` – Add data
- `UPDATE` – Modify data
- `DELETE` – Remove data

Example:

```
INSERT INTO employees (name, salary)
VALUES ('Rahul', 50000);

UPDATE employees
SET salary = 60000
WHERE name = 'Rahul';

DELETE FROM employees
WHERE name = 'Rahul';
```

**Remember:** DML = Data Mein Lagi (लगाई) → Add, update or delete data.

## **3. DDL – Data Definition Language**

Change structure

**Meaning:** I want to create, modify or remove the structure of a database/table.

Imagine building a new register, adding a column to it, or removing the entire register.

Commands:

- `CREATE` – Create a table/database
- `ALTER` – Change table structure
- `DROP` – Delete table/database
- `TRUNCATE` – Remove all rows from a table

Example:

```
CREATE TABLE employees (
    id INT,
    name VARCHAR(100),
    salary INT
);

ALTER TABLE employees
ADD age INT;

DROP TABLE employees;
```

**Remember:** DDL = Design of Data Layout → Changes the table structure, not individual records.

## **4. DCL – Data Control Language**

Control permissions

**Meaning:** Who is allowed to access or modify the database?

Imagine you're the office owner. You decide:

- Rahul can only view employee records.
- Amit can insert and update records.
- Other employees cannot access the database.

Commands:

- `GRANT` – Give permission
- `REVOKE` – Take permission back

Example:

```
GRANT SELECT ON employees TO rahul;

REVOKE SELECT ON employees FROM rahul;
```

**Remember:** DCL = Decide who Can access data.

## **5. TCL – Transaction Control Language**

Manage transactions

**Meaning:** I want to control a group of database operations. Either save the changes or undo them.

Imagine transferring ₹5,000 from Account A to Account B.

Two things must happen:

1. ₹5,000 deducted from A.
2. ₹5,000 added to B.

What if money gets deducted from A but adding it to B fails?

We need to undo the first operation. That's where TCL comes in.

Commands:

- `COMMIT` – Permanently save changes.
- `ROLLBACK` – Undo uncommitted changes.
- `SAVEPOINT` – Create a point to which you can roll back.

Example:

```
BEGIN;

UPDATE accounts
SET balance = balance - 5000
WHERE id = 1;

UPDATE accounts
SET balance = balance + 5000
WHERE id = 2;

COMMIT;
```

If something goes wrong before committing:

```
ROLLBACK;
```

**Remember:** TCL = Transaction Control → Save or undo a group of operations.

## **The ultimate cheat sheet (memorize this)**

| Category | Think of it as      | Main commands                 |
| -------- | ------------------- | ----------------------------- |
| DQL      | Read                | SELECT                        |
| DML      | Change data         | INSERT, UPDATE, DELETE        |
| DDL      | Change structure    | CREATE, ALTER, DROP, TRUNCATE |
| DCL      | Control permissions | GRANT, REVOKE                 |
| TCL      | Save or undo        | COMMIT, ROLLBACK, SAVEPOINT   |

## **Test yourself (without looking above!)**

**SQL quick quiz**

0/5 answered

**1. You want to fetch all employees.**

DML

DQL

DDL



**2. You want to increase an employee's salary.**

DML

DCL

TCL



**3. You want to add a new column to a table.**

DDL

DML

DQL



**4. You want to give a user permission to read a table.**

TCL

DCL

DDL



**5. You want to undo an uncommitted transaction.**

DML

DQL

TCL



Check answers

**One golden trick for interviews:** Don't memorize the full forms alone. Remember these five questions:

- DQL → Can I READ it?
- DML → Can I CHANGE its DATA?
- DDL → Can I CHANGE its STRUCTURE?
- DCL → Can I CONTROL ACCESS?
- TCL → Can I SAVE or UNDO it?