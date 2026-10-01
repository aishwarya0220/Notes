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

- Primary -- uniquely identifies every row; cant be null; acts like a constraint on the table; must be unique; only one primary key constraint per table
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

# Indexing 

- What is index - 

id    name       city
-------------------------
1     Alice      Mumbai
2     Bob        Delhi
3     Carol      Mumbai
4     Dave       Pune
5     Eve        Delhi

SELECT *
FROM Users
WHERE city = 'Mumbai';

Thus we scan - 

Alice   → Mumbai ✓
Bob     → Delhi  ✗                     worst case - takes up O(n)
Carol   → Mumbai ✓
Dave    → Pune   ✗
Eve     → Delhi  ✗

but if have idx on city - CREATE INDEX idx_city ON Users(city);

db maintains roughly a structure like - 

city       → rows
----------------------
Delhi      → 2, 5
Mumbai     → 1, 3
Pune       → 4

making retrieval faster; idx isnt actual row data. rather a db structure that helps navigate to actual data; can have an idx which is not the primary key

What if every attribute is made an index? index makes reads cheaper but makes writes and storage more expensive

instead of --

    INSERT
    ↓
    store row

we have to do --

    INSERT
    ↓
    store row
    +
    update index 1
    +
    update index 2
    +
    update index 3
    +
    update index 4
    +
    update index 5

- B-tree(balanced tree) -- data structure designed to store sorted data and allow searches, sequential access, insertions, and deletions in logarithmic time; leaf nodes contain indexed keys and references to actual data(can store actual data also depending on clustered vs non-clustered); one node can have many childrens unlike binary tree thus has high branching factor; can retrieve range of query; 

                         [50]
                       /      \
                  < 50          > 50
                  /              \
            [20, 35]          [70, 90]

for insertion, tree must preserve its ordering and thus sometimes may consume lot of work. eg. splitting a node(if node becomes full)

- B+ tree -- optimized variant of above; Internal nodes only store keys (routing pointers), while actual data records or record pointers are exclusively stored in the leaf nodes. Furthermore, all the leaf nodes are linked together sequentially via a linked list

- Non-Clustered & clustered indexing -- nahi samjha

- Selectivity -- basically asking: How much does this condition narrow down the rows?

- Composite index -- index created on two or more columns within a single table

- how dbms separates user's view of data from its physical storage. 

1. Physical Level (Internal Schema) – How the data is stored.
eg. dbms actually stores pages, records, indexes, metadata, etc.

2. Logical Level (Conceptual Schema) – What data is stored and how it relates.
eg. we think -> Users(id, name, age)

3. External Level (View Schema) – What specific parts of the data individual users actually see.


# Transaction & Concurrency

- Transaction -- transaction is a logical unit of database work

- Concurrency -- multiple transactions are executing during overlapping periods; thats desirable else others have to wait making system slow thus more concurrency generally gives better throughput, but can make interactions between transactions harder to reason about.

- Dirty read -- occurs when one transaction reads data written by another transaction before that other transaction has committed

- Non repeatable read -- concurrency error that happens when a transaction reads the exact same row twice and gets a different value each time because another transaction updated or deleted that row and committed the change in between those reads

- Phantom read -- happens in a database when a transaction runs the exact same range query twice and gets a different set of rows because another concurrent transaction inserted or deleted matching rows in between