<!-- daily-code-journal: topic_id=rest-api-put -->
# Replace a resource with PUT

**Date (IST):** 2026-12-20  
**Category:** REST APIs  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

PUT targets a known resource URI and generally replaces its representation. Repeating the same PUT has the same intended effect on server state.

## Practical example

```http
PUT /api/preferences/42 HTTP/1.1
Host: example.com
Content-Type: application/json

{"theme":"dark"}
```

## Expected output or usage

```text
Example: HTTP 200 OK or 204 No Content
```

## Time and space complexity

Depends on storage backend and validation.

## Key learning points

- PUT is defined as idempotent at the HTTP method level.
- Document whether omitted fields are removed or defaulted.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
