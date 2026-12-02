# dates

the methods work and compare good with self join

- DATEDIFF() - used to calculate difference between two dates. can use to process rows with a specific difference of dates. eg. in rising temp prob, its reqd to compare with previous day's temp so we used [DATEDIFF(today, yesterday) = 1]

- DATE_SUB() - used to subtract n time from a specific date; syntax - syntax = DATE_SUB(date, INTERVAL value unit); if -nth value doesnt exist it points to null and is not displayed in the joined table


- CTE(common table expression) - creates an intermediary result that can be reused and refernced to our main query; improves readability as we segregate the logic and let main query directly use the result of the cte

WITH cte_name AS (
    -- The subquery that defines your temporary result set
    SELECT column1, column2 
    FROM your_table
    WHERE condition
)
-- The main query that uses the CTE
SELECT * 
FROM cte_name;

- Sequence of commands: 

1. SELECT
2. FROM
3. WHERE (Filters raw rows before grouping)
4. GROUP BY
5. HAVING (Filters summary rows after grouping)
6. ORDER BY (Sorts final results)
7. LIMIT (Restricts output row count)


- GROUP BY - group rows based on the value of columns; almost always paired with aggregate functions(like count(), sum, avg, max, min)

AVG(column) calculates the avg of non-null values

- COALESCE - evaluates list of args from left to right and returns first non-null value; usually used to replace null with a specific value

    COALESCE(argument1, argument2, ...., 0(non-null))

- CASE WHEN - like an if-else condition followed by a result value with an END keyword at the last; else is optional; if cndtn not met and no else statemt then return null

    CASE 
        WHEN condition1 THEN result1
        WHEN condition2 THEN result2
        ELSE default_result
    END

- NULLIF - takes 2 args and compares them. if both args are equal, it returns null. if they're different then returns the first arg; common use cases are wrapping denominator in nullif which turns a 0 into null(dividg by null safely returns null instead of crash) or cleaning placeholder strings into null

    NULLIF(expression1, expression2)

- IFNULL - checks whether an expression is NULL and returns a specified fallback value if it is

    IFNULL(expression, alt_value)

- DISTINCT: used in select statement to return only unique, non-null entries

    COUNT(DISTINCT user_id)

- SELECT COUNT(*) FROM users: this returns the number of rows in the table; can be used as a subquery

COUNT(column) counts the non-null values

SUM(condition) counts the rows satisfying a condition

- DATE_FORMAT(date_column, '%Y-%m') returns only the year and month of the given data. eg. for 2026-01-05, this returns 2026-01. to get the month in letters use %M. to add in a 2 digit day, add %d



# POSTGRES

- docker exec -it <db_container_name> <client_command>: runs a database client command inside an already running database container from your host terminal, attaching an interactive session so you can type queries or run admin commands directly against that database; once inside the session, \l(lists all db), \c <db_name> connects to that db, \dt lists tables in the default 'public' schema thereafter can use mysql query commands. enter \q to exit the psql session ; eg.docker exec -it postgresql psql -U postgres