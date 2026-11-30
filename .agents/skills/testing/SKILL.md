---
name: testing
description: Write, review, or troubleshoot DevTrack pytest tests for new behavior, regressions, and refactoring, including isolated database and API tests.
---

# Testing

Invoke for test design, implementation, review, failure investigation, or preparation
for refactoring. For endpoint implementation, use alongside api-development;
this skill supplies testing guidance, not authority to expand the implementation.

## Workflow

1. Read applicable AGENTS.md files (including tests/AGENTS.md for test changes),
   relevant requirements, and [docs/TESTING.md](../../../docs/TESTING.md).
   Inspect existing code, tests, fixtures, and installed tooling. Use the project
   testing document as the coverage and verification source; do not duplicate it.
2. Identify observable outcomes and relevant normal, boundary, and invalid cases.
   Choose the narrowest useful test layer. Propose a focused plan when needed and
   obtain approval where project instructions require it.
3. For new functionality, require **Red-Green-Refactor**: write a behavior test,
   run it and confirm the intended failure, implement the smallest correct change,
   rerun to green, then refactor and rerun. An unrelated setup error is not red.
   Read [the TDD guide](references/tdd-guide.md) when planning this cycle.
4. Before major refactoring, require passing characterization tests against the
   existing implementation. Read [characterization testing](references/characterization-testing.md)
   for selecting and preserving baseline behavior.
5. Test observable behavior, not private methods, incidental call order, or internal
   data structures. Never weaken tests, remove assertions, or add skips merely to
   make tests pass. Investigate disagreements with requirements before changing expectations.
6. Require isolated test databases; never connect tests to development or production
   data. Match application foreign-key enforcement, clean up resources and overrides,
   control time, and avoid live external services. Read
   [pytest patterns](references/pytest-patterns.md) for fixtures, API/database tests,
   parametrization, boundaries, or exceptions relevant to the task.
7. Run relevant pytest tests and the checks required by docs/TESTING.md. Broaden
   verification when integration risk or failures justify it. Do not install missing
   dependencies without approval or claim unexecuted checks passed. For a test review,
   use [the checklist](references/test-checklist.md).

## Report

Report behavior covered, files changed, important decisions, exact commands and
actual results (including failures, skips, and checks not run), and remaining gaps.
Distinguish illustrative examples from executable project tests and implemented
functionality. Respect the requested scope and pause between development phases.

Read supporting references only when relevant; loading this skill does not require
reading all four.
