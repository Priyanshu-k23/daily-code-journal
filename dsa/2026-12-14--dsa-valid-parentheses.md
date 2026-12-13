<!-- daily-code-journal: topic_id=dsa-valid-parentheses -->
# Validate parentheses with a stack

**Date (IST):** 2026-12-14  
**Category:** Data Structures and Algorithms  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

Push opening brackets and match each closing bracket against the most recent opener. A stack naturally represents nested structure.

## Practical example

```python
def valid(text):
    opening = {"(", "[", "{"}
    pairs = {')': '(', ']': '[', '}': '{'}
    stack = []
    for char in text:
        if char in opening:
            stack.append(char)
        elif char in pairs:
            if not stack or stack.pop() != pairs[char]:
                return False
    return not stack

print(valid("([])"))
print(valid("([)]"))
```

## Expected output or usage

```text
True
False
```

## Time and space complexity

Time: O(n); auxiliary space: O(n) in the worst case.

## Key learning points

- LIFO order is the key property of stacks.
- Reject early when a closing bracket has no matching opener.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
