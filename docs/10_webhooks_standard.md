# Webhook Standards

## Goals
- Consistent handler shape across projects
- Verified origin (signature/auth)
- Idempotency and retries
- Auditable logs

## Standard webhook flow
1. Receive event
2. Verify signature/auth
3. Parse payload into schema
4. Persist event record (for audit)
5. Dispatch business handler
6. Return success (2xx) quickly; heavy work goes to background queue

## Generated structure
- `app/api/v1/webhooks/<name>.py`
- `app/schema/webhooks/<name>.py`
- `app/service/webhooks/<name>_service.py`

## Retry model
- If processing fails:
  - queue retry with exponential backoff (Celery)
  - keep idempotency key to avoid duplicates

## Event logging table (recommended)
- id, provider, event_type, received_at
- payload_hash, idempotency_key
- processing_status, last_error
