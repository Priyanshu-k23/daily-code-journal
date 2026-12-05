<!-- daily-code-journal: topic_id=javascript-filter -->
# Keep matching elements with filter

**Date (IST):** 2026-12-05  
**Category:** JavaScript  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

`filter` builds a new array containing the elements whose callback returns a truthy result.

## Practical example

```javascript
const numbers = [1, 2, 3, 4, 5];
console.log(numbers.filter(n => n % 2 === 0));
```

## Expected output or usage

```text
[ 2, 4 ]
```

## Time and space complexity

Time: O(n); auxiliary space: O(k) for k matches.

## Key learning points

- Use filter to select a subset.
- The input array is not mutated.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
