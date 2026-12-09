<!-- daily-code-journal: topic_id=rest-api-post -->
# Create a resource with POST

**Date (IST):** 2026-12-10  
**Category:** REST APIs  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

POST typically submits data for processing or resource creation. Unlike PUT, POST is not inherently idempotent; retry-safe creation may need an idempotency key.

## Practical example

```http
POST /api/tasks HTTP/1.1
Host: example.com
Content-Type: application/json

{"title":"Write tests"}
```

## Expected output or usage

```text
Example: HTTP 201 Created
Location: /api/tasks/123
```

## Time and space complexity

Depends on validation, storage, and database operations.

## Key learning points

- Use 201 for a successfully created resource.
- Validate payloads on the server.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
