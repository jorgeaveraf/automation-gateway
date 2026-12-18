# Conventions

`POST /v1/jobs` requires `X-API-Key` and a strict envelope with UUID `event_id`, non-empty versioned `kind`, and object-valued opaque JSON `payload`; extra top-level fields are forbidden. A successful queue write and an idempotent duplicate both return `202` with `accepted=true`; `duplicate` distinguishes them. Routing maps kinds to Redis List keys in `REDIS_JOB_QUEUES` JSON. Settings load from environment variables or `.env` and are cached.

## Evidence

- `README.md`
- `automation_gateway/schemas/jobs.py`
- `automation_gateway/api/dependencies.py`
- `automation_gateway/core/config.py`

## Checkout review (2026-12-18)

Require X-API-Key for job submission and strict envelope validation. Route by configured kind and atomically deduplicate event_id together with enqueue. Preserve client/environment retry lanes.

Portable CES content is limited to the root routing instructions, `.ces/repository.json` and the six knowledge domains. `.ces/private/` is locally excluded by CES. Global model configuration and machine registry remain in the user CES home.

## Source evidence

- [README.md](../../README.md)
- [AGENTS.md](../../AGENTS.md)
- [requirements.txt](../../requirements.txt)
- [docker-compose.yml](../../docker-compose.yml)
- [Dockerfile](../../Dockerfile)
- [automation_gateway/tests/integration_app.py](../../automation_gateway/tests/integration_app.py)
- [automation_gateway/tests/support/sandbox_services.py](../../automation_gateway/tests/support/sandbox_services.py)
- [automation_gateway/tests/test_automation_gateway.py](../../automation_gateway/tests/test_automation_gateway.py)
- [automation_gateway/tests/test_connection_worker.py](../../automation_gateway/tests/test_connection_worker.py)
- [automation_gateway/tests/test_n8n_notification_draft.py](../../automation_gateway/tests/test_n8n_notification_draft.py)
- [automation_gateway/tests/test_redis_job_queue.py](../../automation_gateway/tests/test_redis_job_queue.py)
- [.github/workflows/ci.yml](../../.github/workflows/ci.yml)
