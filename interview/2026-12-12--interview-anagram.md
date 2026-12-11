<!-- daily-code-journal: topic_id=interview-anagram -->
# Interview: Are two strings anagrams?

**Date (IST):** 2026-12-12  
**Category:** Interview Preparation  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

Anagrams contain equal character counts. Compare frequency maps after applying any agreed normalization rules.

## Practical example

```python
from collections import Counter

def anagram(a, b):
    return Counter(a.lower()) == Counter(b.lower())

print(anagram("listen", "silent"))
```

## Expected output or usage

```text
True
```

## Time and space complexity

Time: O(n + m); auxiliary space: O(k) distinct characters.

## Key learning points

- Character counts avoid sorting both strings.
- Ask whether whitespace and capitalization matter.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
