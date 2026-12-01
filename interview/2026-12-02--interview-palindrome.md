<!-- daily-code-journal: topic_id=interview-palindrome -->
# Interview: Is a string a palindrome?

**Date (IST):** 2026-12-02  
**Category:** Interview Preparation  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

Normalize letters and digits to lowercase before comparing both ends. Clarify with the interviewer whether spaces and punctuation count.

## Practical example

```python
def is_palindrome(text):
    cleaned = [c.lower() for c in text if c.isalnum()]
    return cleaned == cleaned[::-1]

print(is_palindrome("A man, a plan, a canal: Panama"))
```

## Expected output or usage

```text
True
```

## Time and space complexity

Time: O(n); auxiliary space: O(n) for normalized characters.

## Key learning points

- Clarify normalization requirements first.
- A two-pointer approach can reduce auxiliary space.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
