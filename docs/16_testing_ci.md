# Testing and CI

## Testing layers
1. **Unit tests** for generator (IR building, template rendering, state tracking)
2. **Golden file tests** for templates (snapshot outputs)
3. **Integration tests** that generate a sample project and run:
   - `uvicorn` import checks
   - database migrations (sqlite/postgres in CI)
   - basic CRUD tests via TestClient

## CI checks (required to merge)
- lint (ruff)
- type check (mypy) optional
- tests (pytest)
- formatting check

## Cross-platform CI
Run CI on:
- ubuntu-latest
- windows-latest
to ensure OS independence.

## Release checks
- build package
- run smoke test `codeflow --help`
- verify template pack manifest integrity
