# Stored Procedure Support

## Why
Some projects rely on stored procedures for:
- performance-critical queries,
- compliance/audit requirements,
- reusing legacy DB logic.

## Design
- stored procedure definitions live in:
  - `db/stored_procedures/<proc>.sql` (project-managed)
- generator produces:
  - DAO wrapper functions
  - schema for inputs/outputs (if shape known)
  - endpoint handler (optional)

## Safety
- validate inputs with Pydantic
- use parameterized calls
- log execution metadata (duration, rows) when enabled

## Example (concept)
- `codeflow add-stored-proc get_monthly_sales.sql --endpoint /reports/monthly-sales --method GET`
