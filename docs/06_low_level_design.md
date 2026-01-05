# Low-Level Design (LLD): Modules and Interfaces

## Generator Core API (internal)
- `load_project_config(path) -> ProjectConfig`
- `discover_models(path) -> list[ModelSpec]`
- `build_ir(models) -> IntermediateRepresentation`
- `render(template, context) -> str`
- `write_files(plan) -> WriteReport`
- `update_state(report)`

## Key data structures

### ProjectConfig
- app_name
- orm: sqlalchemy|tortoise
- db: postgres|mysql|sqlite
- modules: {auth, webhooks, jobs, plugins}
- code_style: (formatters, lint)
- generation: (overwrite_strategy, markers, output_paths)

### ModelSpec
- name, table_name
- fields: list[FieldSpec]
- relations: list[RelationSpec]
- flags: soft_delete, timestamps, audit

### FieldSpec
- name, type, nullable, default
- indexes, unique, constraints

### RelationSpec
- kind: fk|m2m|o2m
- target_model
- backref
- on_delete

## Overwrite and preservation strategy
We define explicit categories for outputs:
1. `generated/` files (safe overwrite)
2. `hybrid/` files with markers
3. `manual/` files never touched

### Marker format (example)
```python
# CODEFLOW:BEGIN(custom_logic)
# CODEFLOW:END(custom_logic)
```
Generator rewrites everything outside markers.

## Router conventions
- `/v1/<entity>/` for collection
- `/v1/<entity>/{id}` for detail
- standard query params for list:
  - `page`, `page_size`, `sort`, `q`, `filters`

## Error & response standards
- errors return: `{ "error": { "code": "...", "message": "...", "details": ... } }`
- success returns: `{ "data": ..., "meta": ... }` for list responses
