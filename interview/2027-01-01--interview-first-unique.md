<!-- daily-code-journal: topic_id=interview-first-unique -->
# Interview: First non-repeating character

**Date (IST):** 2027-01-01  
**Category:** Interview Preparation  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

Count frequencies in a first pass, then scan in original order. The first character with count one is the required result.

## Practical example

```python
from collections import Counter

def first_unique(text):
    counts = Counter(text)
    return next((char for char in text if counts[char] == 1), None)

print(first_unique("swiss"))
```

## Expected output or usage

```text
w
```

## Time and space complexity

Time: O(n); auxiliary space: O(k) distinct characters.

## Key learning points

- Frequency counting solves many string questions.
- Preserve original order in the second pass.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
