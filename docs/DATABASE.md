# Database and business rules

Status: planned SQLite schema; no tables have been created.

## Entities and relationships

Projects, tasks, bugs, and learning goals each have an integer primary key `id`
and UTC `created_at` / `updated_at` timestamps. Dates use date-only values.

| Entity | Additional fields |
| --- | --- |
| Project | `name`, `description`, `status` |
| Task | `project_id`, `title`, `description`, `priority`, `status`, nullable `due_date` |
| Bug | `project_id`, `title`, required `description`, `severity`, `status` |
| LearningGoal | `title`, `description`, `category`, `status`, integer `progress_percent`, nullable `due_date` |
| LearningResource | Integer PK `id`, `learning_goal_id`, optional `label`, required `url`; no timestamps required by this plan |

- A project has zero or more tasks and bugs. Each task/bug belongs to exactly one
  existing project and can be reassigned.
- Project deletion is restricted when any task or bug refers to it, including
  finished records. Enforce this in services and database foreign keys.
- Learning goals are independent of projects. Each has zero or more resources;
  deleting a goal cascades to its resources only.
- Resources are managed through goal requests/forms, without a standalone API.

## Allowed values and defaults

| Field | Allowed values | Default |
| --- | --- | --- |
| Project status | `planned`, `active`, `completed`, `on_hold` | `planned` |
| Task status | `todo`, `in_progress`, `done` | `todo` |
| Task priority | `low`, `medium`, `high` | `medium` |
| Bug status | `open`, `in_progress`, `resolved`, `closed` | `open` |
| Bug severity | `low`, `medium`, `high`, `critical` | `medium` |
| Learning status | `not_started`, `in_progress`, `completed` | `not_started` |
| Learning progress | Integer 0–100 | `0` |
| Learning category | Free text | `General` |

## Validation and behavior

- Trim names, titles, and categories. Names/titles require 1–200 characters;
  categories require 1–80 characters. Duplicate names/titles are allowed; IDs
  identify records.
- Descriptions are plain text, at most 10,000 characters. Bug descriptions must
  not be blank.
- Allow at most 50 resources per goal, with absolute HTTP/HTTPS URLs of at most
  2,048 characters. Never fetch their contents.
- Learning `not_started` requires 0%, `in_progress` requires 1–99%, and
  `completed` requires 100%. Reject inconsistent combinations; the UI submits
  status and progress together.
- Accept past deadlines and reopening completed records. Overdue means a deadline
  earlier than today in the configured application timezone and an unfinished
  task/goal. Due today is not overdue; absent deadlines are not overdue.
- Project completion is manual, independent of tasks/bugs. A completed project
  can contain unfinished work; show the counts without changing project status.
- Bug `resolved` means a fix is believed complete; `closed` means the record is
  finished, including issues requiring no fix. Reopening is allowed.
- PATCH validates the complete resulting record. Omitted fields remain unchanged;
  explicit `null` clears only nullable fields. A supplied resource list replaces
  the goal's collection atomically; omission preserves it.
- Deletes are permanent after UI confirmation. Concurrent edits use the last
  successful update; no edit history or optimistic locking is in the MVP.

Enforce enum values, progress bounds, non-null requirements, and foreign keys in
SQLite as well as application validation. Enable SQLite foreign keys on every
connection. Index foreign keys and frequently queried status/deadline fields.

## Analytics definitions

Compute from current records; do not store duplicate counters.

| Metric | Definition |
| --- | --- |
| Project completion rate | Completed projects / all projects |
| Pending tasks | Tasks in `todo` or `in_progress` |
| Completed tasks | Tasks in `done` |
| Project task completion rate | Done tasks / all tasks belonging to that project |
| Overdue items | Unfinished tasks and learning goals with passed deadlines; separate counts and a combined total |

Empty denominators return zero rate and zero total. The UI displays “No projects”
or “No tasks” as appropriate. Manual project status never substitutes for task
completion in these calculations.

## Schema lifecycle and data safety

Use SQLAlchemy for initial schema creation in the first empty database. Schema
creation does not migrate existing tables. Introduce versioned Alembic migrations
when schema evolution becomes necessary; test migrations against a temporary copy
and back up existing data before applying changes. Never silently drop/recreate a
database containing user data. No migrations or tables are created in Phase 2.

Keep the file outside source code at a configurable path. See
[REQUIREMENTS.md](REQUIREMENTS.md) for backup and security requirements.
