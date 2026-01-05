# Overview (Non-technical)

## Why this exists
Backend projects often repeat the same work:
- create database tables,
- write request/response schemas,
- implement CRUD,
- wire routes,
- add auth,
- maintain migrations,
- keep standards consistent.

This repetition wastes time and introduces inconsistency across teams.

## What this tool changes
Instead of writing these parts by hand every time, you describe your data and requirements once, and the tool generates a consistent backend structure for you.

### Example: “Add a Product table”
1. You define the Product model (fields like name, price).
2. The tool automatically creates:
   - API endpoints: create/update/delete/list Product
   - schemas: ProductCreate / ProductUpdate / ProductOut
   - CRUD layer: database operations
   - optional business-service layer stub

If later you add `sku` to Product, the tool detects the change, updates the generated code, and reports any places where manual review is needed.

## What stays manual (on purpose)
Business logic stays in the service layer:
- pricing rules,
- validations,
- workflows,
- integrations with third-party systems.

So developers focus on what makes the product unique.

## CLI now, GUI later
- Early versions use CLI for speed and developer workflows.
- Later, a GUI can visualize models, APIs, and integrations.

## Designed for open-source collaboration
This project is structured to accept contributions safely:
- clear module boundaries,
- strict standards,
- tests and CI gates,
- cross-platform development rules.
