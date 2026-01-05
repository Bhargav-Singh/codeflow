# Implementation Task List (for Codex / Agents)

This file is written as “actionable engineering tasks” that an agent can pick up directly.

## P0 – Repository foundation
- Add `pyproject.toml` with ruff + pytest config
- Add `pre-commit` config
- Add `.gitattributes` for line endings
- Add basic GitHub Actions CI (ubuntu + windows)

## P0 – Generator core
- Implement `ProjectConfig` loading:
  - from CLI flags and optional `codeflow.yaml`
- Implement template loader with override resolution:
  - built-in → project overrides
- Implement renderer:
  - Jinja2 environment + safe filters
- Implement writer:
  - supports dry-run
  - creates directories safely
  - produces `WriteReport`

## P0 – State tracking
- Create `.codeflow/state.json` schema
- Track generated files and template versions
- Implement checksum/hybrid marker validation

## P1 – Model specification
- Define `ModelSpec`, `FieldSpec`, `RelationSpec`
- First version: accept explicit CLI model input
- Next: discovery from SQLAlchemy models (AST import + inspection)

## P1 – Code generation templates
- Scaffold templates for:
  - schema/<entity>.py
  - crud/<entity>_crud.py
  - api/v1/endpoints/<entity>.py
  - service/<entity>_service.py (stub)
- Ensure routers follow standard conventions

## P1 – Migrations
- Implement `migrate --autogenerate` for SQLAlchemy/Alembic
- Support sqlite for local dev; postgres for real deployments

## P2 – Auth module
- JWT auth scaffold:
  - dependencies, token creation, user model stub
- RBAC scaffold:
  - permission names and route dependencies

## P2 – Webhook module
- Webhook handler templates
- Signature verification placeholder
- Event log table + service layer

## P2 – Existing app adoption
- `adopt --mode safe` generates in isolated namespace
- report conflicts without writing

## P3 – Plugin system
- Plugin registry
- Example plugin: Redis cache scaffolding

## Acceptance criteria (global)
- Running `create-project` + `add-model` yields a runnable FastAPI app
- Regeneration preserves custom blocks
- CI passes on Windows and Linux
