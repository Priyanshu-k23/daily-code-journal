<!-- daily-code-journal: topic_id=backend-pagination -->
# Calculate offset-based pagination

**Date (IST):** 2026-12-19  
**Category:** Backend Development  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

Offset pagination selects a bounded page from a sequence or database. Validate page size to avoid requests that consume unreasonable resources.

## Practical example

```python
def paginate(items, page, size):
    if page < 1 or not 1 <= size <= 100:
        raise ValueError("invalid page")
    start = (page - 1) * size
    return items[start:start + size]

print(paginate(list(range(10)), page=2, size=3))
```

## Expected output or usage

```text
[3, 4, 5]
```

## Time and space complexity

Slicing: O(k) time/space for k returned items; database OFFSET scans may cost more.

## Key learning points

- Keep page sizes bounded.
- Cursor pagination is often preferable for very deep pages.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
