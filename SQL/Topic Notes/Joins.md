Let's understand SQL JOINs in a way that you can actually visualize them and never confuse them again.

First, remember one simple thing:

**JOIN = Combining data from two tables using a common column.**

Imagine you have two tables in a college database.

**Table 1: Students**

| student_id | name  |
| ---------- | ----- |
| 1          | Rahul |
| 2          | Amit  |
| 3          | Priya |
| 4          | Neha  |

**Table 2: Fees**

| student_id | amount |
| ---------- | ------ |
| 1          | 5000   |
| 2          | 6000   |
| 5          | 7000   |

Notice:

- Students 1 and 2 exist in both tables.
- Student 3 and 4 exist only in Students.
- Student 5 exists only in Fees.

Our common column is `student_id`.

Now let's understand each JOIN using this same example.

## **1. INNER JOIN – Only matching records**

Think: **Give me only the records that exist in BOTH tables.**

[What to know about SQL INNER JOIN | PDQ](https://images.openai.com/static-rsc-4/IP5hwlHRiLhC9xBHg_IqM3mHvE8V539Ma-Pb2DP1qh7QlRg_yE2a1Z0L0ISd0HY8XKDRtwyIkLlYzKMG1cM6k7fFa-3Kvd8BHeHNYKwnYK9Z_CAuOkQZ925OX8STIYLcrxQdOV195hIE0nOBeUBeKEDUSAjTwA2ZfNTS_2bK8eg?purpose=inline)

[pdq.com](https://www.pdq.com/blog/sql-inner-join/?utm_source=chatgpt.com)

Only student IDs 1 and 2 exist in both tables.

```
SELECT *
FROM Students s
INNER JOIN Fees f
ON s.student_id = f.student_id;
```

Result:

| ID | Name  | Amount |
| -- | ----- | ------ |
| 1  | Rahul | 5000   |
| 2  | Amit  | 6000   |

**Memory trick:** INNER = Common data from both tables.

## **2. LEFT JOIN – Everything from the left table**

Think: **Give me ALL students, whether they have paid fees or not.**

[Joining movie ratings with customer data | SQL](https://images.openai.com/static-rsc-4/mIfiLwn2YXuzZa95ik0gW5d2CNz1Uwsg_7HF5sLza6OAQ54AmFJSwLEH1RJtMqPMizKd2Mh56Z2sFun5GwAa5BczPfyOLGX3dSxry7bPJtbUmHgJdKiuDb1u0pcrhWlF_XDBCoXairhQNLLe6Y8k-i5MQZsqCSK0mpdnIASyMQI?purpose=inline)

[campus.datacamp.com](https://campus.datacamp.com/courses/data-driven-decision-making-in-sql/decision-making-with-simple-sql-queries?ex=5\&utm_source=chatgpt.com)

The left table is Students.

- Rahul → Found in Fees.
- Amit → Found in Fees.
- Priya → Not found in Fees.
- Neha → Not found in Fees.

But we still want all four students!

```
SELECT *
FROM Students s
LEFT JOIN Fees f
ON s.student_id = f.student_id;
```

Result:

| ID | Name  | Amount |
| -- | ----- | ------ |
| 1  | Rahul | 5000   |
| 2  | Amit  | 6000   |
| 3  | Priya | NULL   |
| 4  | Neha  | NULL   |

Why NULL?

Because Priya and Neha don't have matching records in Fees.

**Memory trick:** LEFT = Keep everything from the LEFT table, matching data from the right.

## **3. RIGHT JOIN – Everything from the right table**

Think: **Give me ALL fee records, even if the student isn't present in the Students table.**

[A beginner’s guide to 7 types of SQL JOINs | TablePlus](https://images.openai.com/static-rsc-4/eq63tbmp5UGpgxWINTmUseOLZsPfT9b8FNpHFr0_385zoSepC-ziJlIm25yZdJ0sBdSHqZnmrVF-8Bz0agOSI1LAMKtXOGIsPNjOreiv7K3j13ot-ORnrqLiunx3N70jNdWK-N1oar6ceerufigt0tbvBFTJjqpo-bLR6EoXMlg?purpose=inline)

[tableplus.com](https://tableplus.com/blog/2018/09/a-beginners-guide-to-seven-types-of-sql-joins.html?utm_source=chatgpt.com)

The right table is Fees.

```
SELECT *
FROM Students s
RIGHT JOIN Fees f
ON s.student_id = f.student_id;
```

Result:

| ID | Name  | Amount |
| -- | ----- | ------ |
| 1  | Rahul | 5000   |
| 2  | Amit  | 6000   |
| 5  | NULL  | 7000   |

Student ID 5 exists in Fees, but not in Students.

Still, SQL keeps it because we used RIGHT JOIN.

**Memory trick:** RIGHT = Keep everything from the RIGHT table, matching data from the left.

## **4. FULL OUTER JOIN – Everything from both tables**

Think: **I don't want to miss anyone. Give me ALL records from BOTH tables.**

[JOINS And UNION in Ms SQL. UNION and UNION ALL are SQL operators… | by Vaideek Bhanushali | Medium](https://images.openai.com/static-rsc-4/9_-ULYTi1ykIngfPzwJD5bvP6l4G32I9ZVFe7DlRFPz1PgNIkDUHT2ewk64-4aJyx43Htyhbc6pddw1ohRiFuK9kWY6FLmw46d54d6acFZFVq2bbPbzGfhP2RyUHEU1nKMwdGhfvBW9CYlk4amsRw0UTY_FzrkaSF0nA7p-dxxk?purpose=inline)

[medium.com](https://medium.com/%40vaideekbhanushali/joins-and-union-in-ms-sql-6a3f5f1dab6f?utm_source=chatgpt.com)

```
SELECT *
FROM Students s
FULL OUTER JOIN Fees f
ON s.student_id = f.student_id;
```

Result:

| ID | Name  | Amount |
| -- | ----- | ------ |
| 1  | Rahul | 5000   |
| 2  | Amit  | 6000   |
| 3  | Priya | NULL   |
| 4  | Neha  | NULL   |
| 5  | NULL  | 7000   |

It includes:

- Matching records.
- Left-only records.
- Right-only records.

**Memory trick:** FULL = Everything from both tables.

Note: PostgreSQL and SQL Server support FULL OUTER JOIN directly. MySQL doesn't support it directly; you can achieve the result using LEFT JOIN + RIGHT JOIN with UNION.

## **5. CROSS JOIN – Every possible combination**

This one is slightly different.

Think: **Combine every row of the first table with every row of the second table. Don't look for matching IDs.**

Imagine:

**Colors**

| Color |
| ----- |
| Red   |
| Blue  |

**Sizes**

| Size  |
| ----- |
| Small |
| Large |

```
SELECT *
FROM Colors
CROSS JOIN Sizes;
```

Result:

| Color | Size  |
| ----- | ----- |
| Red   | Small |
| Red   | Large |
| Blue  | Small |
| Blue  | Large |

2 rows × 2 rows = 4 combinations.

If the first table has 4 rows and the second has 3 rows, CROSS JOIN produces 12 rows.

**Memory trick:** CROSS = Every possible combination.

## **6. SELF JOIN – A table joins with itself**

Think: **I want to compare or connect records within the same table.**

Imagine an Employees table:

| employee_id | name  | manager_id |
| ----------- | ----- | ---------- |
| 1           | Rahul | NULL       |
| 2           | Amit  | 1          |
| 3           | Priya | 1          |
| 4           | Neha  | 2          |

Here, `manager_id` refers to another employee's `employee_id`.

We want to find who reports to whom.

```
SELECT
    e.name AS employee,
    m.name AS manager
FROM Employees e
LEFT JOIN Employees m
ON e.manager_id = m.employee_id;
```

Result:

| Employee | Manager |
| -------- | ------- |
| Rahul    | NULL    |
| Amit     | Rahul   |
| Priya    | Rahul   |
| Neha     | Amit    |

Notice something?

We joined Employees with Employees!

We simply gave the same table two different aliases:

- `e` = Employee
- `m` = Manager

**Memory trick:** SELF = Same table talking to itself.

## **The ultimate JOIN cheat sheet**

This is what I want sitting in your subconscious:

| JOIN            | What to remember           |
| --------------- | -------------------------- |
| INNER JOIN      | Only matching records      |
| LEFT JOIN       | Everything from left       |
| RIGHT JOIN      | Everything from right      |
| FULL OUTER JOIN | Everything from both       |
| CROSS JOIN      | Every possible combination |
| SELF JOIN       | Table joins with itself    |

## **One visual memory trick**

**Imagine two tables: A and B**

**A**

Left table

**B**

Right table

- INNER → A ∩ B (common part)
- LEFT → All A + matching B
- RIGHT → All B + matching A
- FULL → All A + All B
- CROSS → A × B (all combinations)
- SELF → A joins A

## **Three important interview points**

**1. What happens when there is no match?**

In LEFT, RIGHT and FULL JOIN, missing-side columns get `NULL`.

**2. Can we use JOIN without a common column?**

Yes. CROSS JOIN doesn't need a matching condition. Other joins generally use `ON` to specify how records match.

**3. Does LEFT JOIN always mean Students table?**

No! LEFT simply means whichever table you write immediately after FROM.

For example:

```
FROM Fees f
LEFT JOIN Students s
ON f.student_id = s.student_id;
```

Now Fees is the LEFT table.

## **Test yourself**

**JOIN mastery test**

1/5

**1. You want only students who have matching fee records.**

LEFT JOIN

INNER JOIN

FULL JOIN



**2. You want all students, even those who haven't paid fees.**

RIGHT JOIN

LEFT JOIN

CROSS JOIN



**3. You want all records from both tables, including unmatched ones.**

INNER JOIN

FULL JOIN

SELF JOIN



**4. You want every possible combination of colors and sizes.**

CROSS JOIN

INNER JOIN

LEFT JOIN



**5. You want to find each employee's manager from the same Employees table.**

FULL JOIN

SELF JOIN

RIGHT JOIN



Check answers

**My advice:** Don't memorize JOIN definitions. Memorize what records you want to KEEP. Once you understand that, choosing the JOIN becomes almost automatic.