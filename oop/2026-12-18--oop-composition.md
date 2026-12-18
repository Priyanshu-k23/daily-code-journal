<!-- daily-code-journal: topic_id=oop-composition -->
# Build behavior with composition

**Date (IST):** 2026-12-18  
**Category:** Object-Oriented Programming  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

Composition gives one object a reference to another object rather than making it a subtype. It keeps responsibilities separate and allows implementations to be swapped.

## Practical example

```python
class Formatter:
    def format(self, message):
        return message.upper()

class Notifier:
    def __init__(self, formatter):
        self.formatter = formatter

    def send(self, message):
        return self.formatter.format(message)

print(Notifier(Formatter()).send("hello"))
```

## Expected output or usage

```text
HELLO
```

## Time and space complexity

Time: O(n) for n-character uppercase conversion; O(n) output space.

## Key learning points

- Composition expresses a has-a relationship.
- Dependency injection makes components easier to test.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
