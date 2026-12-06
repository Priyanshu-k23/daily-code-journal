<!-- daily-code-journal: topic_id=sql-order-by -->
# Sort query results with ORDER BY

**Date (IST):** 2026-12-06  
**Category:** SQL and Databases  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

An `ORDER BY` clause makes result ordering explicit rather than relying on physical insertion order.

## Practical example

```sql
CREATE TABLE scores (name TEXT, points INTEGER);
INSERT INTO scores VALUES ('Ada', 90), ('Lin', 98);
SELECT name FROM scores ORDER BY points DESC;
```

## Expected output or usage

```text
Lin
Ada
```

## Time and space complexity

Typical sort cost: O(n log n) time and O(n) temporary space without an ordered index.

## Key learning points

- Use DESC for descending order.
- Without ORDER BY, output row order is not guaranteed.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
