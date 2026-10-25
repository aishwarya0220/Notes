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
