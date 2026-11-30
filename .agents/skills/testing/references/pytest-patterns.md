# Pytest patterns

All snippets are illustrative, not implemented DevTrack functionality. Imports
from `sample_math` and `example_app` are imaginary. Adapt them only after inspecting
the real code and approved contracts. Dependencies must already be available or
be approved separately. See docs/TESTING.md for project-specific coverage.

## Arrange-Act-Assert, parametrization, and exceptions

Keep setup, the operation, and expectations easy to distinguish. Parametrize
cases that share a behavior; use separate tests for different outcomes.

```python
import pytest

from sample_math import bounded_score


@pytest.mark.parametrize("score", [0, 1, 99, 100])
def test_accepts_scores_at_and_near_limits(score: int) -> None:
    candidate = score  # Arrange
    result = bounded_score(candidate)  # Act
    assert result == score  # Assert


@pytest.mark.parametrize("score", [-1, 101])
def test_rejects_out_of_range_scores(score: int) -> None:
    with pytest.raises(ValueError, match="out of range"):
        bounded_score(score)
```

Here the imaginary contract accepts integers from 0 through 100 inclusive.
Test just below, at, and just above each boundary. Include empty, missing, null,
malformed, or duplicate inputs only where meaningful to the actual contract.
Use specific exception types; assert message text only when it is a stable part
of the interface. A broad `pytest.raises(Exception)` can hide unrelated bugs.

## Fixtures and temporary databases

Use function-scoped fixtures for mutable state so each test starts fresh. Prefer
`tmp_path` SQLite files when multiple connections or persistence after reopening
matter. An in-memory SQLite database can be different for each connection and
therefore needs deliberate pooling if shared across a test client and test setup.

This illustrative fixture creates only the tables supplied by an imaginary
application's metadata, in a fresh temporary file:

```python
from collections.abc import Iterator
from pathlib import Path
from sqlite3 import Connection

import pytest
from sqlalchemy import Engine, URL, create_engine, event

from example_app.models import Base


@pytest.fixture
def test_engine(tmp_path: Path) -> Iterator[Engine]:
    url = URL.create("sqlite+pysqlite", database=str(tmp_path / "test.sqlite3"))
    engine = create_engine(url, connect_args={"check_same_thread": False})

    @event.listens_for(engine, "connect")
    def enable_foreign_keys(connection: Connection, record: object) -> None:
        cursor = connection.cursor()
        try:
            cursor.execute("PRAGMA foreign_keys=ON")
        finally:
            cursor.close()

    try:
        Base.metadata.create_all(engine)
        yield engine
    finally:
        engine.dispose()
```

Enable foreign keys on every connection, matching the application. Close sessions
and clients before disposing the engine; pytest manages the temporary directory.
For rollback tests, reopen a session and assert the persisted state after failure.
Do not rely on rolling back an outer transaction if the code under test commits
independently. A separate temporary database per test still isolates such commits.

## API testing and dependency overrides

Use FastAPI's TestClient with an isolated session dependency. This sketch assumes
a factory whose `database_url` configures **all** database access, including startup,
and an imaginary `/samples` endpoint. Those interfaces do not exist in DevTrack.
Inspect imports, startup/lifespan hooks, and background work before adapting it;
a dependency override alone does not isolate database access in those paths.

```python
from fastapi.testclient import TestClient
from sqlalchemy.orm import Session

from example_app.main import create_app
from example_app.dependencies import get_session


@pytest.fixture
def client(test_engine: Engine) -> Iterator[TestClient]:
    app = create_app(database_url=test_engine.url)

    def isolated_session() -> Iterator[Session]:
        with Session(test_engine) as session:
            yield session

    previous_overrides = app.dependency_overrides.copy()
    app.dependency_overrides[get_session] = isolated_session
    try:
        with TestClient(app) as test_client:
            yield test_client
    finally:
        app.dependency_overrides.clear()
        app.dependency_overrides.update(previous_overrides)


def test_create_sample_returns_name(client: TestClient) -> None:
    payload = {"name": "Example"}
    response = client.post("/samples", json=payload)
    assert response.status_code == 201
    assert response.json()["name"] == "Example"
```

The snippets share imports from the fixture example. Assert documented response
fields and statuses, and verify persisted effects where relevant. Avoid asserting
which repository method a route called. Add invalid-input and missing-resource
cases from the actual API specification, not from invented endpoint assumptions.

## Reliability

Control dates and time at an explicit clock boundary. Use fixed inputs instead
of unseeded randomness, unique temporary paths instead of shared filenames, and
mock HTTP at the dashboard boundary rather than using a live server. Tests must
work alone and must not depend on execution order, sleeps, or leftover state.
