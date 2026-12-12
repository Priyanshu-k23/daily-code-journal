<!-- daily-code-journal: topic_id=python-dictionary-get -->
# Safe dictionary lookup with get

**Date (IST):** 2026-12-13  
**Category:** Python Programming  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

`dict.get(key, default)` reads a value without raising `KeyError` for missing keys. The default is returned only when the key is absent, not when the stored value is `None`.

## Practical example

```python
scores = {"Ada": 95}
print(scores.get("Ada", 0))
print(scores.get("Lin", 0))
```

## Expected output or usage

```text
95
0
```

## Time and space complexity

Average lookup time: O(1); auxiliary space: O(1).

## Key learning points

- Use `get` to supply a missing-key fallback.
- Use membership tests when missing and present-with-None must differ.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
