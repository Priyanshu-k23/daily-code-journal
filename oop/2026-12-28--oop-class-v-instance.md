<!-- daily-code-journal: topic_id=oop-class-v-instance -->
# Understand class and instance attributes

**Date (IST):** 2026-12-28  
**Category:** Object-Oriented Programming  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

Class attributes are shared across instances unless shadowed. Instance attributes live on each object and are appropriate for per-object state.

## Practical example

```python
class Counter:
    created = 0

    def __init__(self):
        Counter.created += 1
        self.value = 0

a, b = Counter(), Counter()
a.value = 7
print(Counter.created, b.value)
```

## Expected output or usage

```text
2 0
```

## Time and space complexity

Construction and attribute access: O(1) each.

## Key learning points

- Instance attributes isolate object state.
- Mutable class attributes can introduce unwanted sharing.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
