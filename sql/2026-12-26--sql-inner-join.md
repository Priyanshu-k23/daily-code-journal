<!-- daily-code-journal: topic_id=sql-inner-join -->
# Join related tables with INNER JOIN

**Date (IST):** 2026-12-26  
**Category:** SQL and Databases  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

An inner join returns pairs of rows whose join condition matches. Qualify common field names using table aliases.

## Practical example

```sql
CREATE TABLE users (id INTEGER, name TEXT);
CREATE TABLE tasks (user_id INTEGER, title TEXT);
INSERT INTO users VALUES (1, 'Ada'), (2, 'Lin');
INSERT INTO tasks VALUES (1, 'Write tests');
SELECT u.name, t.title FROM users u
INNER JOIN tasks t ON u.id = t.user_id;
```

## Expected output or usage

```text
Ada | Write tests
```

## Time and space complexity

Join performance depends on indexes and chosen plan; indexed lookup often helps.

## Key learning points

- INNER JOIN discards unmatched rows.
- Join on actual key relationships.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
