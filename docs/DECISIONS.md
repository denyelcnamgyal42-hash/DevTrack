# Architectural decisions

Status: approved Phase 2 choices with the user's refinements; implementation is
pending. This records rationale; field/API contracts live in their own documents.

| Decision | Rationale and trade-off |
| --- | --- |
| Local-first, single user | Keeps operation simple and offline; no authentication or network exposure in the MVP. |
| Separate Streamlit and FastAPI processes over HTTP | Preserves the required boundary and independent testing; needs two processes and connection-error handling. |
| Services plus a small repository layer | Separates business rules from database operations as required by backend instructions; ordinary functions avoid generic abstractions. |
| Synchronous SQLAlchemy with SQLite | Sufficient for one local user without asynchronous database complexity; multi-user concurrency would require review. |
| Service-owned transactions | Multi-step writes succeed or roll back together; repositories do not independently commit. |
| Retain Python 3.14 | Keep the configured version; verify dependencies during Phase 4 and report incompatibilities before any version change. |
| SQLAlchemy initial schema; Alembic for evolution | Start simply with an empty database, then use versioned migrations when schemas change. Creation is not migration; never silently recreate user data. |
| Restrict project deletion | Prevent accidental loss of related tasks/bugs; the user must remove or reassign them first. |
| Manual project completion | Project status expresses the user's judgment; task completion is computed separately. |
| Independent learning goals | Learning need not belong to a project; resources belong to goals and cascade on goal deletion. |
| Optional date-only deadlines | Tasks/goals need deadlines without time-of-day complexity; overdue uses the configured timezone. |
| Default timezone `Asia/Thimphu` | Matches the developer's environment and remains configurable; timestamps are stored in UTC. |
| Derived analytics | Avoid stale duplicate counters; calculate metrics from current records. |
| Separate filtered CSV reports | Export the user's selected view across all pages; reports are not database backups. |
| Permanent deletes and last successful update wins | Simple single-user behavior; UI confirmation is required, with no recycle bin, edit history, or optimistic locking. |
| Preserve the original learning roadmap | Reusable skills precede backend work; implementation milestones fit inside Phases 4–6, followed by refactoring, MCP, security, and delivery. |

## Scope and implementation boundaries

See [REQUIREMENTS.md](REQUIREMENTS.md) for MVP exclusions and security boundaries.
MCP integration in Phase 8 and final delivery/CI/CD in Phase 10 are future learning
milestones, not authorization for external integrations, deployment, or expanded
MVP scope. Their concrete work requires a phase-specific plan and approval.

Remaining implementation details, such as exact dependency versions, configuration
key names, and API error-envelope/analytics keys, will be specified with tests in
the relevant phase. They must preserve the approved rules and status codes.

The authoritative roadmap and current approval gate are in
[PROGRESS.md](PROGRESS.md).
