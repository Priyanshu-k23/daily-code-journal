<!-- daily-code-journal: topic_id=interview-fizzbuzz -->
# Interview: FizzBuzz and condition order

**Date (IST):** 2026-12-22  
**Category:** Interview Preparation  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

Test divisibility by 15 before checking 3 or 5 separately. This is a common problem for checking control flow and edge cases.

## Practical example

```python
def fizzbuzz(number):
    if number % 15 == 0:
        return "FizzBuzz"
    if number % 3 == 0:
        return "Fizz"
    if number % 5 == 0:
        return "Buzz"
    return str(number)

print([fizzbuzz(n) for n in [3, 5, 15, 7]])
```

## Expected output or usage

```text
['Fizz', 'Buzz', 'FizzBuzz', '7']
```

## Time and space complexity

Each number: O(1) arithmetic; a sequence of n inputs: O(n).

## Key learning points

- Order overlapping conditions from most specific first.
- Discuss assumptions for negative and zero values.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
