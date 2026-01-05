# CodeFlow (temporary name — final name TBD)

An open-source **FastAPI backend automation and scaffolding tool** that generates consistent, production-ready code (models, schemas, CRUD, routes, migrations, auth, webhooks, etc.) so teams can focus on **business logic**.

> This repo currently uses the working name **CodeFlow**. If you are joining as a contributor, expect a rename once we finalize branding.

## What it does
- Scaffolds a FastAPI project with a clean, enterprise-friendly structure.
- Generates **Models → Schemas → CRUD → Routes** from a single source of truth.
- Detects model/schema changes and helps safely update generated code.
- Adds optional modules: auth, webhooks, background jobs, plugins, stored-procedure wiring.
- Works on **Windows + Linux** (no OS-dependent scripts).

## Who it’s for
- Teams building new APIs quickly but want consistent standards.
- Developers adding new tables/endpoints frequently.
- Projects that want “Django-like productivity” while staying in FastAPI.

## Quick start (concept)
> CLI first, GUI later. These commands are the intended UX.

- `codeflow create-project my_app --db postgres --orm sqlalchemy --auth jwt`
- `codeflow add-model Product --fields "name:str,price:float" --relations "category_id:Category"`
- `codeflow migrate`
- `codeflow run`

## Documentation
Start here:
- `docs/00_overview.md` – simple explanation + examples
- `docs/04_architecture.md` – architecture and components
- `docs/15_cli_spec.md` – command specifications
- `docs/20_codex_tasks.md` – implementation-ready task list for agents

## Contributing
See `docs/18_contributing.md`.

## License
TBD (recommended: Apache-2.0 or MIT).
