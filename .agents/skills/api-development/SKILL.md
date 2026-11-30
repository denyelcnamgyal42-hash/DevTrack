---
name: api-development
description: Implement or modify FastAPI endpoints in DevTrack using the approved API specification, layered architecture, input validation and test-driven development.
---

# API Development

## Purpose

Implement consistent, maintainable and tested REST API
endpoints for DevTrack.

## Required Context

Read the applicable AGENTS.md instructions and relevant
sections of:

- docs/API_SPEC.md
- docs/ARCHITECTURE.md
- docs/DATABASE.md
- docs/TESTING.md

Inspect existing implementations before introducing
new patterns.

## Workflow

1. Identify the endpoint requirements and acceptance criteria.
2. Inspect existing routes, schemas, services and repositories.
3. Identify validation rules, error responses and edge cases.
4. Propose a focused implementation plan.
5. Obtain approval where required.
6. Write tests before implementing new behavior.
7. Run the tests and verify the expected failure.
8. Implement the minimum functionality required.
9. Run the tests again and verify that they pass.
10. Refactor if necessary and verify again.
11. Run relevant linting and formatting checks.

## Architecture Rules

- Keep FastAPI routes lightweight.
- Use Pydantic for request and response validation.
- Place business rules in the service layer.
- Place database queries in the repository layer.
- Use SQLAlchemy for database operations.
- Preserve transaction boundaries.
- Follow the documented API status codes.
- Avoid unnecessary abstractions.

## Constraints

- Follow all applicable AGENTS.md instructions.
- Do not modify unrelated functionality.
- Do not introduce dependencies without approval.
- Do not silently change documented API contracts.
- Do not access the real application database during tests.
- Do not commit or push without approval.
- If asked only to plan or review, do not implement changes.

## Output

Report:

- Endpoint and requirements addressed.
- Files created or modified.
- Important technical decisions.
- Validation and error handling.
- Tests executed and their actual results.
- Remaining issues.
