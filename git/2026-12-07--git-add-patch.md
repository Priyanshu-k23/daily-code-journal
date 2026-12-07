<!-- daily-code-journal: topic_id=git-add-patch -->
# Stage only selected changes

**Date (IST):** 2026-12-07  
**Category:** Git and GitHub  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

`git add -p` reviews each change hunk and lets you choose which hunks to stage. This helps keep commits focused.

## Practical example

```bash
git add -p
# Review the patch and answer y/n for each hunk.
```

## Expected output or usage

```text
Usage: Stage one logical fix without staging unrelated edits.
```

## Time and space complexity

Interactive diff scanning depends on the number and size of changes.

## Key learning points

- Small focused commits are easier to review.
- Staging does not create a commit by itself.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
