# ACID Properties - 

ACID properties are a set of properties that ensure database transactions are processed reliably. ACID stands for Atomicity, Consistency, Isolation, and Durability. 

Atomicity ensures that a transaction is completed entirely or not executed at all. 
Consistency ensures that a transaction takes the database from one valid state to another valid state. 
Isolation ensures that concurrent transactions do not improperly interfere with one another. 
Durability ensures that once a transaction is committed, its changes are permanently preserved even in the event of system failure.

# Normalization & Denormalization

Normalization is the process of organizing data into multiple related tables to:

    Reduce unnecessary data duplication,
    Avoid data inconsistencies,
    Prevent update, insert, and delete anomalies,
    Make the database easier to maintain

- 1NF — First Normal Form
    Rule: Every cell must contain a single/atomic value.

- 2NF — Second Normal Form
    Rules: Must already be in 1NF; Must have no partial dependency

- 3NF — Third Normal Form
    Rule: Must already be in 2NF; Must have no transitive dependency

- BCNF — Boyce-Codd Normal Form
BCNF is a stronger version of 3NF.

Rule: Every determinant must be a candidate key; A determinant is something that determines another attribute.

Denormalization means intentionally keeping some redundant/duplicate data to improve performance or simplify queries.
Advantages:

Less duplicate data
Better consistency
Easier updates
Avoids insert/update/delete anomalies
Disadvantage:

More tables
More JOINs
Queries can sometimes become more complex
Denormalization ⚡
You intentionally keep some things together because you use them frequently.

Why denormalize?
Normalization can result in:

More tables
More JOINs
More complicated queries
Sometimes slower reads

So denormalization can be useful when:

Read performance is very important
JOINs are expensive
Data is very large
Reports/dashboards frequently need the same combined data
Performance testing shows that normalization is causing a bottleneck
Disadvantages:
More duplicate data
More storage
Updates become harder
Greater chance of inconsistent data

# Key and types

- Primary -- uniquely identifies every row; cant be null; must be unique; only one primary key constraint per table
use case - Every Student needs an unambiguous identity → student_id

- Foreign -- stores value that refers to a key in another table; represent reltnship b/w tables. 
eg. student.id might be a P.key in a table but can act as a F.key in another table called student-discount-list 

- Candidate key -- are set of columns that can potentially act as primary key by uniquely identify rows. eg. if email, username and user_id are constrained to be unique then can choose any one of them as P.key; however efficiency must be kept in mind(email can be changed thus may cause issues)

- Unique key -- more like a db constraint that prevents 2/+ rows from having same value(s).

- Composite key -- collection of attributes(columns) that collectively form a key. The columns themselves do not necessarily have to be keys individually; composite + P.key can coexist


# Joins and types

fundamental idea - Take rows from table A and combine them with rows from table B when some condition is true; all these are only used for referring purpose and dont make changes to actual db; SQL doesn't require an actual foreign-key constraint for a join; can join on any logical condition.



Eg. for join types -
employees
+----+-------+--------+
| id | name  | dept_id|
+----+-------+--------+
| 1  | Alice | 10     |
| 2  | Bob   | 20     |
| 3  | Carol | 30     |
| 4  | Dave  | NULL   |
+----+-------+--------+

departments
+----+-----------+
| id | dept_name |
+----+-----------+
| 10 | Sales     |
| 20 | Engineering|
| 40 | HR        |
+----+-----------+


- Inner join -- is simply A ∩ B; used when looking only for records that have a corresponding record in both tables.

    SELECT
        employees.name,
        departments.dept_name
    FROM employees
    INNER JOIN departments
        ON employees.dept_id = departments.id;

    Result - 
    Alice | Sales
    Bob   | Engineering


- Left join -- shows every entry from left even if no matching rows in the other table; use-case = find customers who haven't ordered anything

    SELECT
        employees.name,
        departments.dept_name
    FROM employees
    LEFT JOIN departments
        ON employees.dept_id = departments.id;

    Alice | Sales
    Bob   | Engineering
    Carol | NULL
    Dave  | NULL

- Right join -- mirror image of left join; usually written as a left join by changing the table order

    FROM departments d
    LEFT JOIN employees e
        ON e.department_id = d.department_id

- Full outer join -- produces everything from both tables, whether or not there is a match.

    SELECT
        e.name,
        d.department_name
    FROM employees e
    FULL OUTER JOIN departments d
        ON e.department_id = d.department_id;

- Self join -- joining a table to itself

    SELECT
        e.name AS employee,
        m.name AS manager
    FROM employees e
    LEFT JOIN employees m
        ON e.manager_id = m.employee_id;


    employee_id	name	manager_id
        1	    Alice	NULL
        2	    Bob	    1
        3	    Charlie	1
        4	    David	2

    employee	manager
    Alice	    NULL
    Bob	        Alice
    Charlie	    Alice
    David	    Bob

- Cross join -- Every row on left is paired with every row on right; follows a m x n rows model

    SELECT
        c.color,
        s.size
    FROM colors c
    CROSS JOIN sizes s;

    color
    Red
    Blue

    size
    S
    M
    L

    color	size
    Red	    S
    Red	    M
    Red	    L
    Blue	S
    Blue	M
    Blue	L

Joins can multiply rows.

customer_id	name
1	Alice

order_id	customer_id
101	1
102	1
103	1


SELECT *
FROM customers c
JOIN orders o
    ON c.customer_id = o.customer_id;


name	order_id
Alice	101
Alice	102
Alice	103

same can be applied for many-many reltnshps.