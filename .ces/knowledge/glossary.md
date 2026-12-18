# Glossary

- **Job envelope:** Versioned job metadata (`event_id`, `kind`) and opaque JSON payload submitted to the queue.
- **Event ID:** UUID used for enqueue idempotency within the configured TTL.
- **Job kind:** Versioned routing key mapped to a Redis List key by configuration.

## Evidence

- `README.md`
- `automation_gateway/application/ports.py`
- `automation_gateway/schemas/jobs.py`

## Checkout review (2026-12-18)

- Envelope = event metadata and payload.
- kind = versioned queue routing key.
- event_id = deduplication identity.
- retry lane = target-scoped deferred processing.
- checkpoint = durable completed stage.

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
