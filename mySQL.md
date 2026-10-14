# dates

the methods work and compare good with self join

- DATEDIFF() - used to calculate difference between two dates. can use to process rows with a specific difference of dates. eg. in rising temp prob, its reqd to compare with previous day's temp so we used [DATEDIFF(today, yesterday) = 1]

- DATE_SUB() - used to subtract n time from a specific date; syntax - syntax = DATE_SUB(date, INTERVAL value unit); if -nth value doesnt exist it points to null and is not displayed in the joined table