# CLI Specification

## Commands

### `create-project`
Creates a new FastAPI project skeleton.
Options:
- `--db` (postgres/mysql/sqlite)
- `--orm` (sqlalchemy/tortoise)
- `--auth` (none/jwt/oauth2/api_key)
- `--jobs` (none/celery)
- `--webhooks` (on/off)
- `--template-pack` (name/version)

### `add-model`
Generates artifacts for a model/table.
Options:
- `--fields "name:str, price:float"`
- `--relations "category_id:Category(fk)"`
- `--crud` (on/off)
- `--endpoints` (on/off)
- `--service` (on/off)
- `--migrate` (on/off)

### `migrate`
- `--autogenerate`
- `--apply`

### `add-auth`
- `--type jwt|oauth2|api_key`
- `--rbac on|off`

### `add-webhook`
- `--name payment-update`
- `--verify signature|token|none`
- `--retries celery|none`

### `adopt`
Integrates into existing FastAPI app.
- `--mode safe|merge|analyze`
- `--namespace generated`
- `--scan models|db|both`

## UX principles
- Commands are deterministic and idempotent.
- Dry-run available for all write operations.
- Always print a summary report of generated/changed files.
