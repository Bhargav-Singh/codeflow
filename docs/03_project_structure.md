# Base FastAPI Project Structure (Generated)

This is the default structure CodeFlow generates (adaptable via templates):

```
app/
  api/
    v1/
      endpoints/
        <entity>.py
      webhooks/
        <webhook>.py
  alembic/
  core/
    db.py
    logging.py
    config.py
  dao/
    <entity>_dao.py
  service/
    <entity>_service.py
  schema/
    <entity>.py
  crud/
    base_crud.py
    <entity>_crud.py
  utilities/
    exceptions.py
    pagination.py
    responses.py

main.py
settings.py
project.env
constants.py
Dockerfile
requirements.txt (or pyproject.toml)
```

## Responsibility boundaries
- **api/**: HTTP layer only (request parsing, dependencies, response models)
- **schema/**: pydantic IO contracts (Create/Update/Out, filters, pagination)
- **crud/**: generic DB operations + custom overrides
- **dao/**: complex DB queries (joins, aggregates) when CRUD is not enough
- **service/**: business logic orchestration and validations
- **core/**: configuration, DB session, logger, app initialization
- **utilities/**: shared helpers (pagination, errors, response wrappers)
