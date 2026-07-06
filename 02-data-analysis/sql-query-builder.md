# SQL Query Builder from Plain-English Question

> Converts a business question into a correct, readable SQL query against your actual schema — no schema guessing.

## CONTEXT
I'm working with a [database engine, e.g. "PostgreSQL"] database. Here's the relevant schema:
```
[paste CREATE TABLE statements or a column list per table]
```
The business question I need answered is: "[e.g. Which customers placed more than 3 orders in the last 90 days but haven't ordered in the last 14 days?]"

## TASK
Write a SQL query that answers this question. If the question is ambiguous (e.g., "recent" isn't defined), state your assumption in a comment at the top of the query rather than guessing silently.

## FORMAT
A single SQL code block, plus a 2–3 sentence plain-English explanation below it of how the query works (which joins/filters do what).

## EXPECTED RESULT
```sql
-- Assumption: "last 90 days" and "last 14 days" are both relative to CURRENT_DATE.
SELECT c.customer_id, c.name, COUNT(o.order_id) AS order_count
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_date >= CURRENT_DATE - INTERVAL '90 days'
GROUP BY c.customer_id, c.name
HAVING COUNT(o.order_id) > 3
   AND MAX(o.order_date) < CURRENT_DATE - INTERVAL '14 days';
```
Explanation: The query joins customers to their orders, keeps only orders from
the last 90 days, then groups by customer to count orders and check the most
recent order date, filtering to customers who are active-but-lapsed.

## NOTES
- **Variations:** Add "and explain the expected query performance / suggest an index" for a version tuned for large tables.
- **When to use:** Whenever you know the schema and the business question but don't want to hand-write joins.
- **When not to use:** If you don't have the schema handy — get that first, since a guessed schema produces a query that looks right but silently fails.
