# Code Generation Contracts

## Goals
- Generated code should be stable and predictable.
- Manual edits should be safe from regeneration.
- Contributors should understand what is generated vs written by developers.

## File categories
1. **Generated-only** (safe to overwrite)
   - schemas, CRUD base, routers (depending on project policy)
2. **Hybrid**
   - routers/services with custom blocks
3. **Manual**
   - business services, custom endpoints (optional)

## State tracking
`.codeflow/state.json` stores:
- generator version
- template pack version
- list of generated files
- model snapshot hash
- per-file checksum (optional)

## Conflict strategy
- If a generated file was edited outside allowed markers:
  - default behavior: stop and show a diff-like report
  - optional `--force` overwrites after confirmation (CLI), or guided merge (GUI)

## Existing app adoption
- default output namespace:
  - `app/api/v1/endpoints/generated/`
- avoids touching existing endpoints unless explicitly configured.
