<!-- daily-code-journal: topic_id=software-engineering-pure-functions -->
# Prefer pure transformations when practical

**Date (IST):** 2026-12-21  
**Category:** Software Engineering Practices  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

A pure function produces output only from its inputs and does not modify external state. Pure transformations are easy to test and reuse.

## Practical example

```python
def add_tax(amount, rate):
    return round(amount * (1 + rate), 2)

print(add_tax(100, 0.18))
```

## Expected output or usage

```text
118.0
```

## Time and space complexity

Time and auxiliary space: O(1) for scalar arithmetic.

## Key learning points

- Pure functions are deterministic for identical inputs.
- Keep I/O at system boundaries where possible.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
