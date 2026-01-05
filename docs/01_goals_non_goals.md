# Goals and Non-Goals

## Goals
1. **Reduce boilerplate**: generate repetitive FastAPI backend code reliably.
2. **Standardize projects**: consistent API patterns, error handling, pagination, auth wiring.
3. **Keep code maintainable**: safe regeneration, minimal merge conflicts, predictable file layout.
4. **Modular and extensible**: enable optional features through modules/plugins.
5. **Works with existing apps**: adopt into an existing FastAPI codebase without breaking it.
6. **Cross-platform**: Windows + Linux development without OS-specific scripts.

## Non-Goals (for now)
- Replace all developer decision-making (we generate defaults, not business logic).
- Build a full low-code platform.
- Enforce a single ORM forever (we support SQLAlchemy first; others later).
- Solve every deployment environment (we provide good defaults; infra can evolve).
