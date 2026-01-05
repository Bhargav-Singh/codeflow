# Database, Migrations, and Change Detection

## Default path (SQLAlchemy)
- Models in `app/core/models/` or `app/models/`
- Alembic in `app/alembic/`

## Migration workflow
- `codeflow migrate --autogenerate`
- `codeflow migrate --apply`

## Schema change detection
The generator compares:
- current discovered models (ModelSpec list)
- last snapshot in `.codeflow/state.json`

It produces:
- list of added/removed/changed fields
- relationship changes
- affected generated files

## Update strategy
- regenerate schemas always (safe)
- regenerate CRUD where unchanged custom logic exists
- router updates preserve custom blocks
- produce a report for manual review

## Reporting output (example)
- Changed: Product.sku added
- Updated: schema/product.py
- Updated: crud/product_crud.py
- Updated: api/v1/endpoints/product.py (custom blocks preserved)
- Manual review recommended: service/product_service.py (if referenced fields)
