<!-- daily-code-journal: topic_id=python-generator-expression -->
# Stream values with a generator expression

**Date (IST):** 2026-12-23  
**Category:** Python Programming  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

A generator expression produces values lazily rather than creating an entire intermediate list. Aggregators such as `sum` consume it one item at a time.

## Practical example

```python
numbers = range(1, 6)
print(sum(n * n for n in numbers))
```

## Expected output or usage

```text
55
```

## Time and space complexity

Time: O(n); extra space: O(1) for this streaming reduction.

## Key learning points

- Generator expressions avoid intermediate list allocation.
- A generator is consumed as it is iterated.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
