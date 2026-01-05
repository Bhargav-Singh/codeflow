# Tech Stack and Dependencies

## Runtime
- **Python**: 3.10+ (recommend 3.11+ if possible)
- **FastAPI**: web framework
- **Pydantic**: schema validation (v2 compatible)
- **SQLAlchemy**: primary ORM target (async + sync patterns supported later)
- **Alembic**: migrations (SQLAlchemy path)
- **Jinja2**: templating for code generation
- **Typer**: CLI (rich help, subcommands)

## Optional modules
- **Auth**: PyJWT (JWT), Authlib (OAuth2)
- **Background jobs**: Celery + Redis/RabbitMQ
- **Realtime**: WebSockets (FastAPI native), optional pub/sub later
- **Observability**: structlog/loguru + OpenTelemetry (future)

## Dev / Quality
- **pytest**: tests
- **ruff**: linting
- **mypy**: typing checks
- **pre-commit**: local hooks
- **GitHub Actions**: CI

## Packaging
- Recommend **pyproject.toml** with **uv** or **poetry** for dependency management.
- Publish to PyPI later (optional).
