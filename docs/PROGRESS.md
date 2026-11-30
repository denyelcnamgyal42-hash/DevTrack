# Progress and learning roadmap

Updated: 2026-11-30.

## Current state

- Phases 0 and 1 are complete.
- Phase 2 is **awaiting final documentation review**. The requirements and
  architecture plan was approved with refinements; this documentation records it.
- **Phase 3: Reusable agent skills is next**, after approval.
- Implemented: Python package scaffold and greeting command, project metadata,
  and root/nested agent instructions. Python 3.14 is configured and application
  dependencies are not declared.
- Not implemented: application API, schema/tables, business logic, dashboard,
  analytics, exports, and application tests.

## Roadmap and implementation sequence

| Phase | Learning milestone | Application work and dependencies | Status |
| --- | --- | --- | --- |
| 0 | Environment setup | Establish development environment and repository | Completed |
| 1 | Agent configuration | Establish root and nested agent instructions | Completed |
| 2 | Requirements and architecture | Approve scope/design and review the documentation set | Awaiting final documentation review |
| 3 | Reusable agent skills | Define reusable workflows for later development; requires Phase 2 approval | Next; not started |
| 4 | Backend foundation | Verify Python 3.14 dependency compatibility; configure dependencies, lint/tests, settings, SQLAlchemy sessions/initial schema infrastructure, and API startup; requires Phase 3 | Not started |
| 5 | Feature development and TDD | Implement backend slices: projects → tasks/bugs → learning goals/resources → search/filtering, analytics, and CSV; requires foundation | Not started |
| 6 | Dashboard development | Establish HTTP client/connection, then projects → tasks/bugs → learning → analytics/filtering/CSV UI; integrate and smoke-test against Phase 5 contracts | Not started |
| 7 | Refactoring and characterization testing | Capture existing behavior before major refactors, then improve structure with tests passing; requires working features | Not started |
| 8 | MCP integration | Scope and approve an MCP learning exercise; preserve MVP boundaries and seek approval before external service access | Not started |
| 9 | Security and quality assurance | Review validation, local binding, data protection, exports, regression coverage, performance, and backup behavior | Not started |
| 10 | Final delivery and CI/CD | Final documentation, verified startup/backup guidance, delivery checks, and approved CI/CD work; no implicit deployment authorization | Not started |

Within Phase 5, projects come before tasks/bugs because they provide the required
parent records. Learning goals depend only on the foundation. Analytics and
reports follow the core entities. Phase 6 consumes these APIs in small UI slices;
the dashboard connection work from the original implementation sequence belongs
here so reusable skills and backend work retain their roadmap positions.

Use small, tested increments within each phase. Integration/smoke testing begins
in Phase 6 and feeds Phase 9 quality checks; final operating instructions belong
in Phase 10. Introduce Alembic whenever schema evolution becomes necessary rather
than waiting for an arbitrary numbered phase.

## Phase 2 deliverables and review gate

The documentation set comprises [requirements](REQUIREMENTS.md),
[architecture](ARCHITECTURE.md), [API specification](API_SPEC.md),
[database rules](DATABASE.md), [testing strategy](TESTING.md),
[decisions](DECISIONS.md), this progress record, and the [README](../README.md).

Review these documents for consistency with the approved plan and refinements.
No application implementation, dependency installation, table creation, agent
configuration changes, commits, or pushes are part of this documentation task.
Stop here and await approval before starting Phase 3.
