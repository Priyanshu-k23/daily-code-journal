<!-- daily-code-journal: topic_id=software-engineering-type-hints -->
# Document function contracts with type hints

**Date (IST):** 2026-12-31  
**Category:** Software Engineering Practices  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

Python type hints document intended input/output types and enable static analysis. They are not automatically enforced at runtime.

## Practical example

```python
def greeting(name: str) -> str:
    return f"Hello, {name}!"

print(greeting("Ada"))
```

## Expected output or usage

```text
Hello, Ada!
```

## Time and space complexity

Time and space: O(n) for an n-character output.

## Key learning points

- Hints improve editor support and static checking.
- Validation is still required for untrusted runtime inputs.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
