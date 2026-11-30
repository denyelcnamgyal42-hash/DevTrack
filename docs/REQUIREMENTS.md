# Requirements

Status: approved Phase 2 plan with refinements; documentation awaits final review.
All application behavior below is planned, not implemented. Actual delivery status
is tracked in [PROGRESS.md](PROGRESS.md).

## Purpose and scope

Provide one developer with a local-first application for managing projects, tasks,
bugs, learning goals, and progress. Core use requires no internet after installation.

The MVP excludes authentication, cloud synchronization, AI integrations,
collaboration, notifications, recurring tasks, attachments, time tracking,
milestones, deployment, cross-device access, edit history, and optimistic locking.
Later learning-roadmap phases do not implicitly expand MVP product scope.

## Features and acceptance criteria

| Feature | Required behavior and acceptance criteria |
| --- | --- |
| Projects | Create, list, inspect, edit, and delete; persist across restarts; reject blank names; explain and block deletion while related tasks or bugs exist. Completion is manual. |
| Tasks | Create, inspect, edit, delete, and reassign to an existing project; support priority, status, and optional date-only deadline; reject invalid values and project references. |
| Bugs | Create, inspect, edit, delete, and reassign to an existing project; require title and description; support severity and resolution status; allow reopening. |
| Learning | Create, inspect, edit, and delete independent goals with one category, resource links, progress, status, and optional date-only deadline; reject invalid progress and inconsistent status/progress. |
| Analytics | Show project counts and completion rate, pending/completed tasks, task completion rate per project, and overdue tasks/goals; show empty states without division by zero. |
| Search/filtering | Search each feature's name/title and description; combine search and supported filters with AND; paginate lists deterministically. |
| CSV reports | Export separate filtered lists, including all matches beyond the displayed page; provide stable columns, readable statuses, ISO dates, and headers even with no matches. |
| Dashboard | Provide feature pages, forms, details, analytics, and downloads; show loading states and understandable validation/connection errors; confirm deletions and refresh data after successful writes. |

Exact field rules and analytics definitions live in [DATABASE.md](DATABASE.md).
Filter names, pagination, HTTP behavior, and CSV conventions live in
[API_SPEC.md](API_SPEC.md).

## Quality requirements

- Persist data in a file-backed SQLite database outside source code.
- Make successful changes atomic and roll back failed operations.
- Use typed Python, small modules, and separate UI, business rules, and persistence.
- Label inputs clearly and provide actionable errors and empty states.
- Target typical list/summary requests under one second with 10,000 combined
  records on the developer's machine; measure during integration, not assume it.
- Use configurable paths and avoid Windows-only application logic.
- Use isolated test databases, never the real local database.

## Security and local operation

- Bind FastAPI and Streamlit to `127.0.0.1`, assuming a trusted local OS account.
  Local HTTP is not authentication; the MVP is unsuitable for network exposure.
- Validate external inputs with Pydantic and reinforce database constraints.
- Use SQLAlchemy parameter binding, never SQL assembled from user input.
- Treat descriptions as plain text; do not render user input as unsafe HTML.
- Keep credentials out of code and SQLite files, `.env`, caches, and temporary
  reports out of Git. Commit `uv.lock` when dependencies are approved and installed.
- Keep CORS disabled unless a concrete browser-origin requirement emerges;
  Streamlit's server makes the API requests.
- Use HTTP timeouts and clear errors; do not automatically retry writes.
- Accept resource links without fetching them. Ask before accessing external services.
- Return readable errors without SQL, tracebacks, or sensitive information.
- Neutralize formula-like CSV text cells as specified in the API contract.
- Back up by stopping the application and copying the SQLite file. CSV reports
  are not complete backups. Never silently recreate a database containing user data.

See [TESTING.md](TESTING.md) for how these requirements will be verified.
