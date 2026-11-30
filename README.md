# DevTrack

DevTrack is a planned local-first, single-user developer productivity application
for managing projects, tasks, bugs, learning goals, and progress.

## Current status

Phases 0 (environment setup) and 1 (agent configuration) are complete.
Phase 2 (requirements and architecture) is awaiting final documentation review.
Phase 3 (reusable agent skills) is next, subject to approval.

The repository currently contains a Python package scaffold and greeting command,
project metadata, and agent instructions. Application dependencies are not declared;
the API, database, dashboard, and application tests are not implemented. Setup and
run instructions will be added when the corresponding functionality exists.

## Planned technology stack

- Python 3.14, retained pending dependency compatibility checks in Phase 4.
- FastAPI and Pydantic for the HTTP API and input validation.
- SQLAlchemy and SQLite for persistence; Alembic when schema evolution is needed.
- Streamlit for the dashboard, communicating with FastAPI through HTTP.
- uv for package management, pytest for tests, and Ruff for linting and formatting.

## Planned MVP

- Project CRUD (create, read, update, delete).
- Tasks with project relationships, priorities, statuses, and optional deadlines.
- Bugs with project relationships, severity, and resolution status.
- Independent learning goals with categories, resources, and progress.
- Completion and overdue analytics, search, filtering, and separate CSV reports.

The MVP runs locally without authentication, cloud synchronization, or AI APIs.
See the requirements for the full scope and exclusions.

## Documentation

| Document | Purpose |
| --- | --- |
| [Requirements](docs/REQUIREMENTS.md) | Scope, acceptance criteria, and quality requirements |
| [Architecture](docs/ARCHITECTURE.md) | Components, responsibilities, and planned structure |
| [API specification](docs/API_SPEC.md) | Endpoints, responses, filters, and exports |
| [Database](docs/DATABASE.md) | Entities, constraints, and business rules |
| [Testing](docs/TESTING.md) | TDD, test coverage, and verification strategy |
| [Decisions](docs/DECISIONS.md) | Approved choices and trade-offs |
| [Progress](docs/PROGRESS.md) | Learning roadmap, implementation sequence, and status |
