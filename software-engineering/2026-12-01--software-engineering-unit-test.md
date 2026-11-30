<!-- daily-code-journal: topic_id=software-engineering-unit-test -->
# Write a focused unit test

**Date (IST):** 2026-12-01  
**Category:** Software Engineering Practices  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

A unit test checks one small behavior and captures expectations. Tests should be deterministic, isolated and easy to understand.

## Practical example

```python
import unittest

def add(a, b):
    return a + b

class AdditionTests(unittest.TestCase):
    def test_two_numbers(self):
        self.assertEqual(add(2, 3), 5)

result = unittest.TestResult()
AdditionTests('test_two_numbers').run(result)
print(result.wasSuccessful())
```

## Expected output or usage

```text
True
```

## Time and space complexity

Test execution: O(1) for scalar addition.

## Key learning points

- A test should express one expected behavior.
- Use assertions rather than relying on printed values.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
