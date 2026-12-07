<!-- daily-code-journal: topic_id=oop-inheritance -->
# Reuse and specialize behavior with inheritance

**Date (IST):** 2026-12-08  
**Category:** Object-Oriented Programming  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

A subclass can override a method from its parent class. Polymorphic callers interact with the common method interface.

## Practical example

```python
class Animal:
    def speak(self):
        return "some sound"

class Dog(Animal):
    def speak(self):
        return "woof"

print(Dog().speak())
```

## Expected output or usage

```text
woof
```

## Time and space complexity

Method call: O(1) for this example; O(1) additional space.

## Key learning points

- Overriding changes behavior in a subclass.
- Prefer composition over deep inheritance trees.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
