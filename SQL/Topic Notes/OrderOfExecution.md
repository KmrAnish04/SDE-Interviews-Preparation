The easiest way to understand SQL execution order is to imagine that **SQL is preparing a result step by step, just like a person processing a task.**

Let's use one example throughout.

Imagine you have an `employees` table:

| id  | name  | department | salary |
| --- | ----- | ---------- | ------ |
| 1   | Rahul | IT         | 60000  |
| 2   | Amit  | HR         | 40000  |
| 3   | Priya | IT         | 80000  |
| 4   | Neha  | HR         | 50000  |
| 5   | Karan | IT         | 70000  |

Suppose your manager asks:

"Find the average salary of each department, but show only departments whose average salary is above 55000. Sort them from highest to lowest."

How would you solve this logically?

## **First, understand the story behind the execution order**

## **SQL's 8-step thinking process**

1. **FROM + JOIN — Where is my data?**

   First, find the table(s) from which you need information. If multiple tables are needed, JOIN them.

   *Think: Bring the raw material.*
2. **WHERE — Which individual rows do I need?**

   Filter unwanted rows before grouping.

   *Think: Remove unnecessary employees.*
3. **GROUP BY — How should I organize the data?**

   Group employees department-wise.

   *Think: Make separate baskets for IT and HR.*
4. **HAVING — Which groups do I want to keep?**

   Filter entire groups based on aggregate conditions.

   *Think: Keep only departments whose average salary is above 55000.*
5. **SELECT — What information should I display?**

   Calculate average salary and select the department name.

   *Think: Prepare the final report.*
6. **DISTINCT — Are there duplicate results?**

   Remove duplicate rows if DISTINCT is specified.

   *Think: Remove repeated entries.*
7. **ORDER BY — In what order should I arrange the result?**

   Sort departments by average salary, highest first.

   *Think: Arrange the report.*
8. **LIMIT / OFFSET — How many results should I show?**

   Keep only the requested number of rows, optionally skipping some first.

   *Think: Show only the first few entries.*

## **Now see the actual SQL query**

```sql
SELECT
    department,
    AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 55000
ORDER BY avg_salary DESC
LIMIT 5;
```

Notice something interesting:

We WRITE `SELECT` first, but SQL LOGICALLY EXECUTES `FROM` first.

That's the whole trick!

**Let's see what happens at each step**

**Step 1: FROM employees**

Bring all employees.

5 rows

Rahul, Amit, Priya, Neha, Karan

**Step 2: WHERE**

No WHERE condition in this query, so nothing is removed.

**Step 3: GROUP BY department**

**IT**

- Rahul: 60K
- Priya: 80K
- Karan: 70K

**HR**

- Amit: 40K
- Neha: 50K

Now we have 2 groups instead of 5 individual rows.

**Step 4: HAVING AVG(salary) > 55000**

| Department | Average |
| ---------- | ------- |
| IT         | 70000   |
| HR         | 45000   |

HR is removed because its average is below 55000.

1 group remains

**Step 5: SELECT**

Select department and calculate average salary.

| department | avg_salary |
| ---------- | ---------- |
| IT         | 70000      |

**Step 6: DISTINCT**

No duplicates to remove.

**Step 7: ORDER BY**

Sort by average salary descending. Only one row exists, so no visible change.

**Step 8: LIMIT 5**

Keep maximum 5 rows. We have only one.

Final result

| department | avg_salary |
| ---------- | ---------- |
| IT         | 70000      |

## **Now, what does the last paragraph mean?**

This is actually a very important interview concept.

Let's break it into two parts.

### **1. Why can't we use a SELECT alias inside WHERE?**

Consider:

```sql
SELECT
    name,
    salary * 12 AS annual_salary
FROM employees
WHERE annual_salary > 600000;
```

Here, `annual_salary` is an alias.

We created it inside SELECT:

```sql
salary * 12 AS annual_salary
```

But remember the execution order:

1. FROM
2. WHERE
3. SELECT

When SQL reaches WHERE, the SELECT expression hasn't been processed yet.

So `annual_salary` doesn't exist at that stage.

Incorrect in standard SQL

**Correct approach:**

```sql
SELECT
    name,
    salary * 12 AS annual_salary
FROM employees
WHERE salary * 12 > 600000;
```

But look at this:

```sql
SELECT
    name,
    salary * 12 AS annual_salary
FROM employees
ORDER BY annual_salary DESC;
```

Valid

Why?

Because ORDER BY executes after SELECT. By then, `annual_salary` has been created.

**Subconscious memory trick:**

- WHERE = Alias not born yet.
- SELECT = Alias is born.
- ORDER BY = Alias is available.

### **2. Why can't we use a window function inside WHERE?**

First, understand what a window function does.

Imagine you want to rank employees based on their salary.

```sql
SELECT
    name,
    salary,
    RANK() OVER (ORDER BY salary DESC) AS salary_rank
FROM employees;
```

Result:

| Name  | Salary | Salary_Rank |
| ----- | ------ | ----------- |
| Priya | 80000  | 1           |
| Karan | 70000  | 2           |
| Rahul | 60000  | 3           |
| Neha  | 50000  | 4           |
| Amit  | 40000  | 5           |

Now suppose you want only employees whose rank is 1 or 2.

You might try:

```sql
SELECT
    name,
    salary,
    RANK() OVER (ORDER BY salary DESC) AS salary_rank
FROM employees
WHERE salary_rank <= 2;
```

But this doesn't work in standard SQL.

**Why?**

Because WHERE runs before SELECT, and the window function's result is calculated as part of the SELECT processing stage.

SQL doesn't know the rank yet when WHERE runs.

**Solution: Use a subquery.**

```sql
SELECT *
FROM (
    SELECT
        name,
        salary,
        RANK() OVER (ORDER BY salary DESC) AS salary_rank
    FROM employees
) AS ranked_employees
WHERE salary_rank <= 2;
```

What's happening?

1. Inner query calculates the ranks.
2. Inner query produces a result containing `salary_rank`.
3. Outer query receives that result as a table.
4. Outer WHERE filters employees whose rank is 1 or 2.

Think of it like this: **First calculate the marks, then filter students based on their marks.**

## **The one thing I want you to memorize**

# **Bring → Filter → Group → Filter → Select → Clean → Sort → Limit**

### Remember: Funny Workers Gather, Have Snacks, Drink Orange Lemonade.
### FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT

| SQL         | Your brain should say |
| ----------- | --------------------- |
| FROM / JOIN | Bring data            |
| WHERE       | Filter rows           |
| GROUP BY    | Make groups           |
| HAVING      | Filter groups         |
| SELECT      | Choose and calculate  |
| DISTINCT    | Remove duplicates     |
| ORDER BY    | Sort                  |
| LIMIT       | Restrict results      |

One clarification: This is the **logical execution order**, not necessarily the physical order in which the database engine performs operations. The query optimizer may rearrange actual operations to make the query faster while preserving the correct result.

## **Test whether it has clicked**

**Execution order quiz**

0/4 answered

**1. You want to filter employees by salary before grouping. Which clause?**

HAVING

WHERE

ORDER BY



**2. You grouped employees by department. Now you want departments with average salary above 50K.**

WHERE

HAVING

DISTINCT



**3. You created an alias total_salary in SELECT. Where can you generally use it directly?**

WHERE

ORDER BY

FROM



**4. You want to filter employees based on RANK(). What is the usual solution?**

Put RANK() in WHERE

Use a subquery

Use DISTINCT



Check answers