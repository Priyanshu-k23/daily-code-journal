<!-- daily-code-journal: topic_id=backend-input-validation -->
# Validate business inputs at the boundary

**Date (IST):** 2026-12-09  
**Category:** Backend Development  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

Even when the frontend validates data, the backend must independently enforce constraints because clients can send arbitrary requests.

## Practical example

```python
def create_username(raw):
    if not isinstance(raw, str) or not 3 <= len(raw) <= 20:
        raise ValueError("invalid username length")
    if not raw.isalnum():
        raise ValueError("username must be alphanumeric")
    return raw.lower()

print(create_username("Ada123"))
```

## Expected output or usage

```text
ada123
```

## Time and space complexity

Time: O(n) for input length n; output space: O(n).

## Key learning points

- Do not trust client-side validation alone.
- Normalize after validating the expected input type.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
