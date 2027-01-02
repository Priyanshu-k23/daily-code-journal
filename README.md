# Daily Code Journal

A structured collection of small, practical programming lessons, published automatically by GitHub Actions from a **curated, reviewed topic library**. Each entry includes an explanation, runnable or illustrative example, expected result or usage, relevant complexity, and takeaways.

**Transparency:** This repository uses automated publishing. A commit on a given day means the publishing workflow ran and added a pre-reviewed lesson; it does **not** claim the repository owner personally wrote code that day. No AI API, paid service, or generated filler is involved.

## How publishing works

- **Primary schedule:** 09:00 India Standard Time (03:30 UTC) every day; GitHub may delay or miss scheduled jobs.
- **Recovery check:** 12:17 IST (06:47 UTC) the same day. A successful primary publication prevents a second commit.
- **Manual trigger:** Actions → **Publish reviewed daily coding topic** → **Run workflow**.
- One unpublished entry is selected from the next category in the ten-category rotation. When a category is exhausted, the script uses the next category with an unused topic.
- Existing daily entries are immutable; `data/published.json` records published topic IDs and IST dates.
- When no new topic is available or the IST date was already published, no commit is made.

## Learning dashboard

<!-- DAILY_ENTRIES_START -->
**Published topics:** 41  
**Latest update (IST):** 2027-01-02  
**Reviewed library size:** 100  
**Remaining unpublished topics:** 59

## Categories

| Category | Published | Available in library |
| --- | ---: | ---: |
| Python Programming | 5 | 10 |
| Data Structures and Algorithms | 4 | 10 |
| JavaScript | 4 | 10 |
| SQL and Databases | 4 | 10 |
| Git and GitHub | 4 | 10 |
| Object-Oriented Programming | 4 | 10 |
| Backend Development | 4 | 10 |
| REST APIs | 4 | 10 |
| Software Engineering Practices | 4 | 10 |
| Interview Preparation | 4 | 10 |

## Published learning entries

| Date (IST) | Category | Topic |
| --- | --- | --- |
| 2027-01-02 | Python Programming | [Pair iterables with zip](<python/2027-01-02--python-zip.md>) |
| 2027-01-01 | Interview Preparation | [Interview: First non-repeating character](<interview/2027-01-01--interview-first-unique.md>) |
| 2026-12-31 | Software Engineering Practices | [Document function contracts with type hints](<software-engineering/2026-12-31--software-engineering-type-hints.md>) |
| 2026-12-30 | REST APIs | [Partially update a resource with PATCH](<rest-api/2026-12-30--rest-api-patch.md>) |
| 2026-12-29 | Backend Development | [Build a small time-to-live cache](<backend/2026-12-29--backend-cache-ttl.md>) |
| 2026-12-28 | Object-Oriented Programming | [Understand class and instance attributes](<oop/2026-12-28--oop-class-v-instance.md>) |
| 2026-12-27 | Git and GitHub | [Review staged changes before commit](<git/2026-12-27--git-diff-cached.md>) |
| 2026-12-26 | SQL and Databases | [Join related tables with INNER JOIN](<sql/2026-12-26--sql-inner-join.md>) |
| 2026-12-25 | JavaScript | [Extract object fields with destructuring](<javascript/2026-12-25--javascript-destructuring.md>) |
| 2026-12-24 | Data Structures and Algorithms | [Fixed-size sliding window sum](<dsa/2026-12-24--dsa-sliding-window.md>) |
| 2026-12-23 | Python Programming | [Stream values with a generator expression](<python/2026-12-23--python-generator-expression.md>) |
| 2026-12-22 | Interview Preparation | [Interview: FizzBuzz and condition order](<interview/2026-12-22--interview-fizzbuzz.md>) |
| 2026-12-21 | Software Engineering Practices | [Prefer pure transformations when practical](<software-engineering/2026-12-21--software-engineering-pure-functions.md>) |
| 2026-12-20 | REST APIs | [Replace a resource with PUT](<rest-api/2026-12-20--rest-api-put.md>) |
| 2026-12-19 | Backend Development | [Calculate offset-based pagination](<backend/2026-12-19--backend-pagination.md>) |
| 2026-12-18 | Object-Oriented Programming | [Build behavior with composition](<oop/2026-12-18--oop-composition.md>) |
| 2026-12-17 | Git and GitHub | [Read a concise commit history](<git/2026-12-17--git-log-one-line.md>) |
| 2026-12-16 | SQL and Databases | [Group rows and count records](<sql/2026-12-16--sql-group-by.md>) |
| 2026-12-15 | JavaScript | [Aggregate values with reduce](<javascript/2026-12-15--javascript-reduce.md>) |
| 2026-12-14 | Data Structures and Algorithms | [Validate parentheses with a stack](<dsa/2026-12-14--dsa-valid-parentheses.md>) |
| 2026-12-13 | Python Programming | [Safe dictionary lookup with get](<python/2026-12-13--python-dictionary-get.md>) |
| 2026-12-12 | Interview Preparation | [Interview: Are two strings anagrams?](<interview/2026-12-12--interview-anagram.md>) |
| 2026-12-11 | Software Engineering Practices | [Simplify control flow with guard clauses](<software-engineering/2026-12-11--software-engineering-guard-clauses.md>) |
| 2026-12-10 | REST APIs | [Create a resource with POST](<rest-api/2026-12-10--rest-api-post.md>) |
| 2026-12-09 | Backend Development | [Validate business inputs at the boundary](<backend/2026-12-09--backend-input-validation.md>) |
| 2026-12-08 | Object-Oriented Programming | [Reuse and specialize behavior with inheritance](<oop/2026-12-08--oop-inheritance.md>) |
| 2026-12-07 | Git and GitHub | [Stage only selected changes](<git/2026-12-07--git-add-patch.md>) |
| 2026-12-06 | SQL and Databases | [Sort query results with ORDER BY](<sql/2026-12-06--sql-order-by.md>) |
| 2026-12-05 | JavaScript | [Keep matching elements with filter](<javascript/2026-12-05--javascript-filter.md>) |
| 2026-12-04 | Data Structures and Algorithms | [Two Sum with a hash map](<dsa/2026-12-04--dsa-two-sum.md>) |
| 2026-12-03 | Python Programming | [Track positions with enumerate](<python/2026-12-03--python-enumerate.md>) |
| 2026-12-02 | Interview Preparation | [Interview: Is a string a palindrome?](<interview/2026-12-02--interview-palindrome.md>) |
| 2026-12-01 | Software Engineering Practices | [Write a focused unit test](<software-engineering/2026-12-01--software-engineering-unit-test.md>) |
| 2026-11-30 | REST APIs | [Read a resource with GET](<rest-api/2026-11-30--rest-api-get.md>) |
| 2026-11-29 | Backend Development | [Read configuration from environment variables](<backend/2026-11-29--backend-env-vars.md>) |
| 2026-11-28 | Object-Oriented Programming | [Protect invariants with encapsulation](<oop/2026-11-28--oop-encapsulation.md>) |
| 2026-11-27 | Git and GitHub | [Inspect working-tree changes](<git/2026-11-27--git-status.md>) |
| 2026-11-26 | SQL and Databases | [Filter database rows with WHERE](<sql/2026-11-26--sql-where-filter.md>) |
| 2026-11-25 | JavaScript | [Transform arrays with map](<javascript/2026-11-25--javascript-map.md>) |
| 2026-11-24 | Data Structures and Algorithms | [Binary search on sorted data](<dsa/2026-11-24--dsa-binary-search.md>) |
| 2026-11-22 | Python Programming | [List comprehensions with a filter](<python/2026-11-22--python-comprehensions.md>) |
<!-- DAILY_ENTRIES_END -->

## Bonus lessons

- 2026-12-01 (IST) · [Test pagination at its boundaries](bonus/2026-12-01--unit-test-boundaries.md)
- 2026-11-29 (IST) · [Validate a PORT environment variable](bonus/2026-11-29--validate-env-port.md)
- 2026-11-26 (IST) · [Count missing values with SQL COUNT](bonus/2026-11-26--sql-count-null.md)
- 2026-11-26 (IST) · [Filter missing values with SQL IS NULL](bonus/2026-11-26--sql-filter-null.md)
- 2026-11-25 (IST) · [Count duplicates in sorted data with Python's bisect](bonus/2026-11-25--python-bisect-count.md)

## Repository contents

- `.github/workflows/daily-commit.yml`: scheduled and manual GitHub Actions publisher.
- `scripts/daily_update.py`: validated, idempotent Python publisher; standard library only.
- `content/topics.json`: reviewed topic catalog; expandable without API calls.
- `data/published.json`: append-only publication ledger; **do not clear it**.
- `python/`, `dsa/`, `javascript/`, `sql/`, `git/`, `oop/`, `backend/`, `rest-api/`, `software-engineering/`, `interview/`: category directories containing dated Markdown notes created when published.
- `tests/`: offline tests for validation and idempotency.
- [`SETUP.md`](SETUP.md): full first-time GitHub setup, testing, and attribution checklist.

## Local commands (optional)

```bash
python scripts/daily_update.py --validate
python scripts/daily_update.py --dry-run
python -m unittest discover -s tests -v
```

Running `python scripts/daily_update.py` without a flag **writes a new entry** for the current IST date, if eligible. Only do so when you intend to publish or test in a disposable copy.

## Adding reviewed lessons

Add a new, unique object to `content/topics.json` with `id`, `category`, `title`, `explanation`, `code_language`, `code`, `expected_output`, `complexity`, and 2–6 `key_points`. Use a unique lowercase hyphenated ID and one of the ten category slugs. Validate examples and run `--validate` and tests before merging. Once published, keep that topic's ID, title, and category unchanged; add a new topic rather than repurposing an old one.

**Limits:** Scheduled runs can be delayed/dropped, Actions can be disabled, and branch rules may block writes. No automation can guarantee a green square every day. A GitHub profile square also depends on GitHub's contribution-counting rules.
