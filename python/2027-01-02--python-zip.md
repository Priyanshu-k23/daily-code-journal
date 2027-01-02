<!-- daily-code-journal: topic_id=python-zip -->
# Pair iterables with zip

**Date (IST):** 2027-01-02  
**Category:** Python Programming  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

`zip` combines elements in matching positions. By default it stops at the shortest iterable; `strict=True` can raise on mismatched lengths in modern Python.

## Practical example

```python
names = ["Ada", "Grace"]
scores = [95, 98]
print(dict(zip(names, scores)))
```

## Expected output or usage

```text
{'Ada': 95, 'Grace': 98}
```

## Time and space complexity

Time: O(n) to build the dictionary; auxiliary space: O(n).

## Key learning points

- Use `zip` for parallel sequences.
- Validate lengths if truncation would be unsafe.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
