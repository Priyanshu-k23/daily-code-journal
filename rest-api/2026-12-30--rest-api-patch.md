<!-- daily-code-journal: topic_id=rest-api-patch -->
# Partially update a resource with PATCH

**Date (IST):** 2026-12-30  
**Category:** REST APIs  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

PATCH applies an update document to an existing resource. Whether a particular PATCH request is idempotent depends on the patch semantics.

## Practical example

```http
PATCH /api/users/42 HTTP/1.1
Host: example.com
Content-Type: application/merge-patch+json

{"display_name":"Ada"}
```

## Expected output or usage

```text
Example: HTTP 200 OK
{"id":42,"display_name":"Ada"}
```

## Time and space complexity

Depends on update semantics and database operations.

## Key learning points

- PATCH is designed for partial updates.
- A field replacement patch may be idempotent; an increment operation may not be.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
