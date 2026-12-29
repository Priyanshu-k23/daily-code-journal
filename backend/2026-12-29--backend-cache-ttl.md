<!-- daily-code-journal: topic_id=backend-cache-ttl -->
# Build a small time-to-live cache

**Date (IST):** 2026-12-29  
**Category:** Backend Development  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

A TTL cache stores a value and an expiration deadline. Check time when reading so stale entries are not returned. Real concurrent services also need synchronization/eviction.

## Practical example

```python
from time import monotonic

cache = {}
def put(key, value, ttl_seconds):
    cache[key] = (value, monotonic() + ttl_seconds)

def get(key):
    item = cache.get(key)
    return item[0] if item and monotonic() < item[1] else None

put("status", "ok", 10)
print(get("status"))
```

## Expected output or usage

```text
ok
```

## Time and space complexity

Average cache get/put: O(1); storage: O(n) entries.

## Key learning points

- Use a monotonic clock for elapsed-time deadlines.
- TTL expiry checks do not automatically reclaim all stale entries.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
