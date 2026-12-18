# Known-Errors

- **OPEN, configuration dependent:** Without Redis URL or a configured kind-to-List routing map, an authenticated job request returns HTTP 503, `Redis job queue is not configured`.
- **OPEN, dependency dependent:** Redis failure before confirmation returns HTTP 503; no successful acceptance response is sent.
- **OPEN, configuration dependent:** A kind without a configured List key returns HTTP 422.
- **OPEN, configuration dependent:** If the API key setting is absent, the protected route returns HTTP 503, `Service authentication is not configured`.

## Evidence

- `README.md`
- `automation_gateway/api/dependencies.py`
- `automation_gateway/api/jobs.py`
- `automation_gateway/infrastructure/redis_job_queue.py`
- `automation_gateway/tests/test_automation_gateway.py`

## Checkout review (2026-12-18)

Missing Redis configuration returns 503; an unmapped kind returns 422. Public /health is liveness only. Acceptance must follow confirmed enqueue, while worker completion requires its own receipt.

Use the cited tests and current source contract to reproduce a reported failure. Record the observed symptom, exact boundary, confirmed cause, correction and target verification when a new incident is established.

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
