# Testing strategy

Status: planned; no application test suite exists yet. Phase 2 verification is a
documentation review, not evidence of working application behavior.

## Development workflow

Use pytest and TDD: write a failing behavior test (red), implement the smallest
working change (green), then improve structure with tests passing (refactor).
Follow Arrange–Act–Assert and test observable behavior rather than internal details.
Never weaken assertions merely to make tests pass.

Use temporary, isolated SQLite databases. Never use development or production
data. Enable the same foreign-key constraints as the application. Mock HTTP for
dashboard tests and avoid external service calls.

## Coverage plan

| Layer | Required coverage |
| --- | --- |
| Unit | Learning status/progress consistency, overdue boundaries, analytics calculations, CSV sanitization |
| Database integration | Foreign keys, restricted project deletion, resource cascades, persistence after reopening, atomic writes/rollback, search/filtering, pagination |
| API | CRUD, success/error statuses, missing IDs, malformed/invalid inputs, invalid references, PATCH semantics, resource replacement, exports |
| Dashboard | Forms, validation/loading/connection errors using mocked HTTP; confirmation and refresh behavior; no direct database access |
| End-to-end smoke | Start both processes, create related records, update progress, check analytics, download CSV, restart and verify persistence |

## Important boundaries and regressions

- Empty datasets and zero-task projects; no division by zero.
- Blank/oversized fields, invalid enum values, duplicate names, and Unicode.
- Learning progress 0, 1, 99, 100 and out-of-range values; mismatched status.
- Missing/invalid project references and deletion blocked by finished children too.
- PATCH omission versus explicit null; validation against existing field values.
- Resource count/URL limits, invalid schemes, replacement rollback, and cascading
  removal on goal deletion.
- Deadlines absent, yesterday, today, and tomorrow; timezone boundaries around
  midnight; finished and reopened items. Use a controlled clock/date in tests.
- Manual project completion with unfinished children; independent task metrics.
- Literal search wildcards, combined filters, and stable ordering for equal timestamps.
- Filtered exports exceeding one page, empty headers, BOM, Unicode, quotes,
  newlines, JSON resource cells, and formula-like text.
- Unreachable backend and write failures without automatic write retries.

Before major refactoring in Phase 7, add characterization tests that capture
existing observable behavior. There is no substantive application behavior to
characterize at the planning stage. When migrations become necessary, test data
preservation and versioned schema upgrades on isolated databases.

## Verification gates

Phase 4 checks dependency compatibility with Python 3.14 and establishes the test
and Ruff configuration. Report incompatibilities before changing Python versions.
After implementation steps, run relevant pytest tests, Ruff lint, and Ruff format
checks. Broaden checks when integration or new failures justify it.

Integration verification includes the smoke flow and measuring the response-time
target in [REQUIREMENTS.md](REQUIREMENTS.md) with 10,000 combined records. Phase 9
reviews security boundaries and quality; Phase 10 establishes final delivery/CI
checks. Pause for approval between development phases.
