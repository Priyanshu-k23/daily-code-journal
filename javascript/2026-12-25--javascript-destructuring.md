<!-- daily-code-journal: topic_id=javascript-destructuring -->
# Extract object fields with destructuring

**Date (IST):** 2026-12-25  
**Category:** JavaScript  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

Object destructuring binds selected properties to local variables. A default value applies when the property is `undefined`.

## Practical example

```javascript
const user = { name: "Ada" };
const { name, role = "developer" } = user;
console.log(`${name}: ${role}`);
```

## Expected output or usage

```text
Ada: developer
```

## Time and space complexity

Time and auxiliary space: O(1) for a fixed number of fields.

## Key learning points

- Destructuring improves readability for known properties.
- Defaults apply to undefined, not null.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
