<!-- daily-code-journal: topic_id=dsa-two-sum -->
# Two Sum with a hash map

**Date (IST):** 2026-12-04  
**Category:** Data Structures and Algorithms  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

Store already-seen numbers and their indices. For each number, look for the complement needed to reach the target, yielding a linear-time solution.

## Practical example

```python
def two_sum(numbers, target):
    seen = {}
    for i, number in enumerate(numbers):
        if target - number in seen:
            return (seen[target - number], i)
        seen[number] = i
    return None

print(two_sum([2, 7, 11, 15], 9))
```

## Expected output or usage

```text
(0, 1)
```

## Time and space complexity

Average time: O(n); auxiliary space: O(n).

## Key learning points

- Look up complements before inserting the current element.
- A dictionary trades extra memory for fast lookup.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
