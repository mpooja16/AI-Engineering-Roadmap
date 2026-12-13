# SQL Fundamentals

## Relational model
A relational database stores data in tables. Rows represent records; columns represent attributes. Primary keys identify rows, while foreign keys express relationships.

## Query order (conceptual)
A useful mental model is FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT. Actual database execution may use a different optimized plan.

## Example

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
WHERE active = TRUE
GROUP BY department
HAVING COUNT(*) >= 3
ORDER BY employee_count DESC;
```

## Important topics
- INNER JOIN returns matching row combinations.
- LEFT JOIN preserves all rows from the left side and fills unmatched right-side columns with NULL.
- GROUP BY aggregates rows into groups.
- A window function computes across related rows without collapsing them into one row per group.
- An index can speed up reads but consumes storage and adds write/maintenance cost.

## Practice
Create `customers` and `orders` tables, add keys, insert sample records, and write queries for total spend per customer, customers with no orders, and monthly order counts.
