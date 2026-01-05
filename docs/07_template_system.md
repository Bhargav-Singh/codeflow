# Template System

## Where templates live
- Built-in templates ship inside the generator package:
  - `codeflow/templates/<pack>/...`
- Project-level overrides:
  - `<project>/.codeflow/templates/...`

## Resolution order
1. Project overrides
2. Built-in templates

## Template packs
A template pack is a named folder with:
- `manifest.json` (version + supported features)
- Jinja templates for files:
  - endpoints, schemas, crud, services, config

## Context variables (examples)
- `project`: name, paths, modules
- `model`: name, table, fields, relations
- `auth`: mode, dependencies, scopes
- `db`: driver, url, session pattern

## Template versioning
- Stored in `.codeflow/state.json`
- Upgrades via explicit command:
  - `codeflow templates upgrade --to <version>`

## Formatting
After rendering, run formatters:
- `ruff format` (or `black`) in a cross-platform way using Python APIs or subprocess with care.
