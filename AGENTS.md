
# DevTrack - Agent Instructions

## Project Overview

DevTrack is a personal developer productivity application
for managing projects, tasks, bugs and learning goals.

## Technology Stack

- Python
- FastAPI
- SQLite
- SQLAlchemy
- Pydantic
- Streamlit
- uv for package management
- pytest for testing
- Ruff for linting and formatting

## Coding Standards

- Write simple, readable and maintainable code.
- Use type hints for Python functions.
- Follow separation of concerns.
- Avoid unnecessary dependencies and abstractions.
- Reuse existing code where appropriate.
- Do not modify unrelated files.

## Development Workflow

- Inspect relevant files before making changes.
- Propose a plan before complex implementations.
- Wait for approval before major architectural changes.
- Implement features in small, manageable steps.
- Explain important technical decisions.
- Ask before making significant assumptions.

## Testing

- Use pytest for automated testing.
- Follow test-driven development for new features.
- Write characterization tests before major refactoring.
- Include edge cases and invalid inputs.
- Never weaken tests simply to make them pass.
- Run relevant tests after implementation.

## Commands

- Install dependencies: uv sync
- Run tests: uv run pytest
- Lint: uv run ruff check .
- Format: uv run ruff format .

## Security

- Never hardcode credentials or API keys.
- Never commit .env files.
- Validate all external inputs.
- Do not expose sensitive information.
- Ask before accessing external services.

## Git Rules

- Review existing changes before modifying files.
- Never discard user changes.
- Never commit, push or deploy without approval.
- Avoid destructive Git commands.

## Learning Mode

The developer is learning professional agentic coding.

- Explain unfamiliar concepts in simple language.
- Explain why an approach was selected.
- Help the developer understand generated code.
- Do not implement the entire project in one task.
- Wait for approval between development phases.

## Task Completion

After each implementation, report:

1. What was implemented.
2. Files created or modified.
3. Important technical decisions.
4. Tests and verification results.
5. Remaining issues and recommended next steps.
