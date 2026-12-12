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

- B+ tree -- optimized variant of above; generally follows a hierarchy of root -> internal nodes -> leaf node; Internal nodes only store keys & routing pointers to guide the search downward, while actual data records or record pointers are exclusively stored in the leaf nodes. Furthermore, all the leaf nodes are linked together sequentially via a linked list which help turn range queries into a fast single tree lookup followed by a sequential scan(WHERE id BETWEEN 500 and 700), eliminating the need to repeatedly climb back up and down the tree for every matching record; B-tree index stores every single indexed ID and its reference, even if there are trillions of them. Because B-trees (specifically B+ trees, which almost all modern databases use) are exceptionally wide and flat, holding trillions of entries only requires a handful of steps to search;

- a database page is the smallest fixed-size chunk of data that a database engine reads from or writes to disk in a single I/O operation; instead of fetching one row or one byte at a time, the database loads whole pages into memory (a buffer pool or cache) so nearby records are ready right away; each tree node contains a single database page(each stores around 1000 ids); thus root stores 1 page which points towards thousands of child pages by storing only lightweight routing keys and tiny page pointers instead of full rows; similarly internal nodes due to their high branching factor point reference to trillions of keys; 

- B+ tree improvements over B-tree: 
in b-tree: Every node—including the root and internal nodes—stores both the key and the data/row pointer. Because those heavy data payloads take up space inside every page, fewer keys fit per page; Keys are scattered across all levels of the tree, and leaf nodes are not linked together. To run a range query (WHERE id BETWEEN 100 AND 500), the database must do an expensive in-order traversal—bouncing repeatedly up to parent nodes and back down into child branches, triggering random disk reads; A search might stop early at the root if it gets lucky, or travel all the way to a leaf—meaning query latency varies unpredictably

in b+ trees: internal nodes store only keys and child page pointers (no row data or row pointers). With much smaller entries, a single 16 KB internal page can pack 2x to 5x more keys; 100% of the keys exist in the bottom leaf layer, and every leaf node is connected via a doubly linked list; Every single lookup travels from the root to a leaf node, giving every point query a consistent, predictable number of page reads

- Clustered indexing -- actual table rows are stored directly inside the leaf level of the clustered index rather than as a separate copy somewhere else; leaf nodes generally hold index key + the full data row; eg. mysql inno db
eg. ID	Name
    1	Amit
    2	Rahul
    3	Sneha
    4	Zoya

- Non-clustered indexing -- stores an index key + a pointer/reference to the row which contains data we're looking for; can have multiple indexes; eg. postgres
eg. Name	Location
    Amit	→ Row 1
    Rahul	→ Row 2
    Sneha	→ Row 3
    Zoya	→ Row 4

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

- race condition occur due to interleaving

- interleaving - executing multiple transactions concurrently by switching back and forth between their individual operations (like reading and writing data) rather than waiting for one transaction to completely finish before starting the next

- Dirty read -- occurs when one transaction reads data written by another transaction before that other transaction has committed and which eventually may have rolledback

- Non repeatable read -- concurrency error that happens when a transaction reads the exact same row twice and gets a different value each time because another transaction updated or deleted that row and committed the change in between those reads

- Phantom read -- happens in a database when a transaction runs the exact same range query twice and gets a different set of rows because another concurrent transaction inserted or deleted matching rows in between; extra row is k/a phantom

- - Isolation levels -

1) Read Committed - helps fix dirty read by viewing recently committed data at the time of db changes; however non-rep8ble and phantoms are possible; multi step reasoning based transaction can break; 
eg. 1. Check inventory = 1
    2. Decide that item can be sold
    3. Insert order

2) Repeatable read - Once a transaction has established a view of data, reads of that data remain consistent throughout the transaction, subject to the database's exact implementation; it is implemented by snapshot isolation or strict locking(exp of these 2 given below)


It behaves like --       Transaction T1

                ┌───────────────────────────────┐
                │ stable snapshot / read view   │
                │                               │
                │   Statement 1 → state A       │
                │   Statement 2 → state A       │
                │   Statement 3 → state A       │
                └───────────────────────────────┘

3) Serializable - establishes that concurrent execution must produce a result equivalent to some serial ordering of the transactions; it is different from serial execution <- executes only one transactions at a time thus v.safe but terrible concurrency

- - Concurrency control mechanisms -

1) multi-version concurrency control(mvcc) - Instead of keeping only one version of a row, the database conceptually maintains multiple versions; MVCC snapshot is not a full physical copy of the entire database. It is better to think of a snapshot as metadata that defines what versions of data are visible to a transaction; offers less lock contention; better for read-heavy workloads; extra storage thus more disk space, memory thus expensive; write-write conflict still exist
Snapshot isolation - method that ensures all reads in a transaction see a consistent snapshot of the data as it existed when the transaction started; its anomaly is write skew

- write skew - two transactions read overlapping data, make independent decisions based on that data, and write to different rows—allowing both to commit while secretly violating a global business rule or constraint. suppose hospital states one doc must be active on call; 2 docs simulataneously on call; both check each others active state and shut off their phone thus breaking the rule

2) Strict locking - database uses locks aggressively enough to prevent unsafe interleavings
eg. T1 locks relevant rows/ranges
    T2 must wait
can be effective but may cause: blocking, deadlocks, reduced concurrency

3) two-phase locking - involves 2 phases:
growing phase - transactions acquire locks
shrinking phase - locks start to release; once releasing phase starts no new locks are acquired

# Locks

1) Pessimistic - assume conflicts are likely → thus lock the resource before modifying it and make competing transactions wait; doesnt simply involve locking a row, rather depends on compatibility rules; issues include: blocking of other pending transactions; deadlock (eg. transactn A locks a/c 1 and then a/c 2 and meanwhile B locks a/c 2 and then a/c 1 leading to a deadlock where after first transaction completion both wait. thus must include an abortion logic) 

2) Optimistic - assume conflicts are uncommon → don't lock; detect a conflict when committing and reject/retry if necessary; commonly implemented using a conditional update involving version number; expensive if conflicts frequent; retries can amplify load(in case many req contend for one record); better for distributed workflows(indpdt operations)


# SQL vs noSQL

	                    SQL	                                 NoSQL
Data model	        Tables/rows	                Documents, key-value, wide-column, graph
Schema	            Usually predefined	        Often flexible/dynamic
Relationships	    Excellent	                Usually limited/denormalized
Joins	            Powerful	                Usually avoided
Transactions	    Excellent, mature	        Varies by database
Consistency	        Usually strong	            Varies; often designed for eventual consistency
Scaling	            Traditionally vertical,	    Often designed for horizontal scaling
            modern SQL can scale horizontally too
Querying	        Very expressive	            Depends heavily on database
Best for	       Relational/business data;    Large-scale or flexible workloads


- noSQL includes different data models

1) document - better for user-profile, content mgt, api(use json so document database stores data in the exact same JSON-like structure, meaning you can pass database records directly through your API without transforming or mapping them)
2) key-value - better for cache, fast lookups, etc
3) graph - designed around reltnshp. 
eg.     Alice → knows → Bob
        Bob → works_at → Company X
        Alice → purchased → Product Y
useful when we trying to map out reltnshp

- noSQL is based on BASE model acting as alternative to strict ACID; its basic idea is:
Basically Available(BA) → system tries to respond even if some nodes fail.

Soft state(S) → data may temporarily be in an inconsistent/intermediate state.

Eventual consistency(E) → replicas may differ briefly, but eventually become consistent.

- disadv - data duplications(eg. entry exist and a field is updated, thus denormalizing data to optimize access patterns); favor eventual consistency; 

- CAP theorem - expl tradeoff in distributed db; states -> distributed system can guarantee at most two of these three properties at the same time: C — Consistency, A — Availability, P — Partition Tolerance

1) consistency - Every read gets the most recent write or an error. eg: If update bank balance from ₹1,000 to ₹500, every database node should immediately show ₹500.
2) availability - Every request receives a response, even if some nodes are unavailable. eg: If one database server goes down, another server should still respond to your request
3) partition tolerance -  system continues working even when there is a network failure between database nodes. eg. Node A and Node B cannot communicate, but the system must continue operating.

- Why cant have all 3 together?

Suppose a user updates data on Node A, but because of the network partition, Node B doesn't receive the update. Now a user asks Node B for that data. The system has two choices:

Return the old data → availability is maintained, but consistency is lost.

Refuse/wait for the update → consistency is maintained, but availability is lost.

Therefore, during a network partition, you generally have to choose between Consistency and Availability.