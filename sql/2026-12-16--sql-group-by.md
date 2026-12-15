<!-- daily-code-journal: topic_id=sql-group-by -->
# Group rows and count records

**Date (IST):** 2026-12-16  
**Category:** SQL and Databases  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

`GROUP BY` aggregates rows with the same key; `COUNT(*)` counts rows in each group, including rows with null values.

## Practical example

```sql
CREATE TABLE orders (region TEXT);
INSERT INTO orders VALUES ('West'), ('East'), ('West');
SELECT region, COUNT(*) FROM orders GROUP BY region ORDER BY region;
```

## Expected output or usage

```text
East | 1
West | 2
```

## Time and space complexity

Usually O(n) for hash grouping or O(n log n) for sorting, implementation dependent.

## Key learning points

- GROUP BY produces one row per group.
- COUNT(*) includes all rows in the group.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
