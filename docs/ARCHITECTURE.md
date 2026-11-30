# Architecture

Status: planned; no backend, database, or dashboard is implemented.

## Request flow

```text
User -> Streamlit -> HTTP -> FastAPI / Pydantic -> Services
                                                    |
                                              Repositories
                                                    |
                                              SQLAlchemy -> SQLite
```

The dashboard displays forms and results. Routes receive requests; services decide
whether an action is allowed; repositories read and write records.

| Component | Responsibility |
| --- | --- |
| Streamlit | Reusable pages/components, input collection, loading/error states; no business logic or direct database access. |
| Dashboard HTTP client | Backend URL, timeouts, request handling, and translation of API errors into user feedback. |
| FastAPI routes | Lightweight request/response handling; call services. |
| Pydantic schemas | Validate shapes, lengths, enum values, dates, and URLs; separate create, update, and response models. |
| Services | Business rules, relationship checks, transactions, analytics, and CSV behavior. |
| Repositories | SQLAlchemy persistence, queries, filters, ordering, and counts. |
| Database infrastructure | Engine configuration, SQLite foreign keys, and a session per request through dependency injection. |

Use synchronous SQLAlchemy and synchronous FastAPI handlers for this single-user
application. Services control transaction boundaries; repositories may flush
(send pending changes to the database) but do not independently commit. This keeps
multi-step writes atomic. Failed operations roll back and sessions are closed.

Use ordinary functions and small modules. Avoid generic base repositories,
dependency-injection frameworks, queues, and plugin systems.

## Planned repository structure

Create files only when their feature needs them; preserve existing instruction files.

```text
src/devtrack/
    __init__.py
    main.py
    config.py
    db.py
    models/
    schemas/
    api/
        dependencies.py
        routes/
    services/
    repositories/
dashboard/
    app.py
    api_client.py
    pages/
    components/
tests/
    conftest.py
    unit/
    integration/
    dashboard/
docs/
data/                 # Planned local database location; must be ignored by Git
pyproject.toml
uv.lock               # Added when dependencies are installed
README.md
```

Configuration supplies the database path, backend URL, and application timezone
(default `Asia/Thimphu`). Store timestamps in UTC and display them locally.
The backend and dashboard run as separate local processes.

Python 3.14 compatibility is checked during Phase 4 before any proposed version
change. Initial schema creation uses SQLAlchemy; subsequent schema evolution uses
Alembic. See [DATABASE.md](DATABASE.md) for data safety and schema lifecycle.

Security requirements are maintained in [REQUIREMENTS.md](REQUIREMENTS.md),
trade-offs in [DECISIONS.md](DECISIONS.md), and delivery order in
[PROGRESS.md](PROGRESS.md).
