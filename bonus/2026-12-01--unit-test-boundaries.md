# Test pagination at its boundaries

Published December 1, 2026 (IST) as a bonus lesson.

A pagination calculation should handle an empty result, an exact multiple of the page size, and a final partial page. Test those cases together. The exact-multiple case catches an implementation that always adds an extra page, and the partial-page case catches one that rounds down.

```javascript
function pageCount(total, pageSize) {
  if (!Number.isSafeInteger(total) || total < 0 ||
      !Number.isSafeInteger(pageSize) || pageSize <= 0) {
    throw new RangeError("Invalid pagination input");
  }
  return Math.ceil(total / pageSize);
}

for (const [total, size, expected] of [[0, 10, 0], [20, 10, 2], [21, 10, 3]]) {
  if (pageCount(total, size) !== expected) {
    throw new Error(`Unexpected page count for ${total} items at size ${size}`);
  }
}
```

The example treats an empty result as zero pages. If your interface displays an empty first page, keep that display decision separate from the count. The function also rejects a zero page size so the division cannot produce an infinite page count.
