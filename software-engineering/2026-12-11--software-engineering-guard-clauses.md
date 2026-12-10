<!-- daily-code-journal: topic_id=software-engineering-guard-clauses -->
# Simplify control flow with guard clauses

**Date (IST):** 2026-12-11  
**Category:** Software Engineering Practices  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

Check invalid or trivial cases early, then keep the main path unindented. This reduces nesting without changing business logic.

## Practical example

```python
def discount(price, member):
    if price < 0:
        raise ValueError("invalid price")
    if not member:
        return price
    return price * 0.9

print(discount(100, True))
```

## Expected output or usage

```text
90.0
```

## Time and space complexity

Time and auxiliary space: O(1).

## Key learning points

- Use early returns for preconditions.
- Guard clauses improve readability when branches are independent.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
