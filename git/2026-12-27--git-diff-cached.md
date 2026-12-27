<!-- daily-code-journal: topic_id=git-diff-cached -->
# Review staged changes before commit

**Date (IST):** 2026-12-27  
**Category:** Git and GitHub  
**Publishing method:** Automated from a curated, reviewed topic library.

## Explanation

`git diff --cached` shows changes in the index compared with the last commit. This is the exact patch you are preparing to commit.

## Practical example

```bash
git diff --cached
```

## Expected output or usage

```text
Usage: Review what would be included in the next commit.
```

## Time and space complexity

Diff cost scales with the changed lines.

## Key learning points

- Review staged content to catch accidental files.
- The index and working tree can differ.

---

*Scheduled publication is automated; it does not imply live coding on this date.*
