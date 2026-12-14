<!-- daily-code-journal: topic_id=javascript-reduce -->
# Aggregate values with reduce

**Date (IST):** 2026-12-15  
**Category:** JavaScript  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

`reduce` carries an accumulator through an array. Supply an initial value to define the result of an empty array.

## Practical example

```javascript
const prices = [10, 20, 5];
console.log(prices.reduce((sum, price) => sum + price, 0));
```

## Expected output or usage

```text
35
```

## Time and space complexity

Time: O(n); auxiliary space: O(1) for scalar aggregation.

## Key learning points

- Provide an initial accumulator value.
- Reduce is for combining items into one result.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
