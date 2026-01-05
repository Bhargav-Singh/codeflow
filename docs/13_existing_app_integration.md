# Using CodeFlow in an Existing App

## Goal
Adopt code generation without breaking current code.

## Adoption modes
1. **Safe namespace mode (recommended)**
   - generate into `app/api/v1/endpoints/generated/`
   - no changes to existing routes
2. **Selective merge mode**
   - generator can update specific routers if markers exist
3. **Read-only analysis mode**
   - produces a report without writing files

## Discovery
- detect FastAPI app entry point
- locate existing routers and settings
- allow mapping to match project conventions

## Conflict avoidance
- do not overwrite files without explicit ownership in `.codeflow/state.json`
- if conflict, stop and report

## Migration adoption
- if project already uses Alembic:
  - integrate with current alembic.ini and versions folder
- if not:
  - scaffold Alembic, or run in “no-migrations” mode
