# Authentication and Security

## Supported auth modes
1. **JWT (recommended default)**
   - access token (short TTL)
   - refresh token (optional)
2. **OAuth2**
   - external identity providers
3. **API Keys**
   - for service-to-service or external partners

## Where auth applies
- HTTP layer (`api/`) via FastAPI dependencies
- Service layer may accept a `Principal` object (user/service identity)

## RBAC (Role Based Access Control)
- roles stored in DB (or config for small apps)
- route decorators/dependencies enforce permissions
- permission naming standard:
  - `product:create`, `product:read`, etc.

## Security practices
- no secrets committed; use `.env` and secret managers later
- dependabot + CodeQL enabled in GitHub settings
- minimal dependencies, pinned versions in lockfile

## Threat model basics
- injection prevention: parameterized queries, ORM usage
- auth tokens validated consistently
- webhook signature verification
- stored procedure inputs validated
