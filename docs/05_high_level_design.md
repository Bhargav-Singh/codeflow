# High-Level Design (HLD)

## Primary workflows

### 1) Create a new project
Input:
- project name
- ORM choice (SQLAlchemy first)
- database (postgres/mysql/sqlite)
- auth module (optional)
- background jobs (optional)
- webhook module (optional)

Output:
- full project skeleton
- default config files
- standard middleware + error handling

### 2) Add a model (table) and CRUD
Input:
- Model name and fields
- Relationships (foreign keys, m2m)
- Options: pagination, soft delete, audit fields

Output:
- model file (if requested)
- schema file(s)
- CRUD file(s)
- endpoint router file
- service stub
- migration (optional)

### 3) Update after model changes
Input:
- updated model definitions
- “update mode” flags (safe/force)

Output:
- updated generated artifacts
- report listing affected endpoints/services requiring manual review
- new migration scripts

### 4) Adopt into an existing FastAPI app
Input:
- project path + configuration mapping
- selected entities to generate
- conflict strategy

Output:
- generates into a dedicated namespace to avoid collisions
- provides a migration plan and mapping report

## Design choices
- Prefer predictable file layout over magic.
- Keep business logic in `service/`.
- Keep DB access patterns in `crud/` and `dao/`.
- Keep HTTP layer thin (api/).

## Versioning strategy
- Semantic versioning for the generator.
- Template pack version pinned in `.codeflow/state.json`.
- Breaking template changes require a major version bump or explicit upgrade command.
