---
name: api-integration-contract
description: Review and test the API contract between a storefront and a back-office system: OpenAPI, versioning, auth between services, idempotency, error model, retries, resilience, stock/order sync. Use when working on the API connecting the two systems.
---

# API integration contract

## Contract-first checklist
- OpenAPI 3 spec exists in `docs/api/openapi.yaml` and matches the code (generate or validate in CI).
- Every endpoint documents: auth, roles, request/response schema, error codes, idempotency, rate limits.
- Single error model: `{ code, message, details, requestId }`; stable machine-readable `code`.
- Versioning in the path; breaking changes require a new version and a deprecation window.

## Service-to-service concerns
- Auth: signed tokens or API keys per client, rotated; separate credentials per environment.
- Timeouts everywhere (connect and read); retries only for idempotent operations, with backoff and jitter; circuit breaker.
- Idempotency-Key header on create order/payment/refund; server stores key + result for a window.
- Concurrency control: ETag/version column for stock and price updates to avoid lost updates.
- Event flow: define whether stock/order changes are pushed (webhooks/queue) or pulled; at-least-once delivery means consumers must be idempotent; dead-letter queue and replay.
- Degraded mode: define what the storefront does when the back-office is down (serve cached catalog, disable checkout with a clear message, queue orders).
- Data ownership: a single source of truth for stock, price, and order status; document it.

## Contract tests
- Validate real responses against the OpenAPI schema (Schemathesis, Dredd, Pact, or framework-native).
- Negative cases: invalid body, missing auth, wrong role, unknown id, conflict (409), unprocessable (422), too many requests (429).
- Consumer-driven: storefront's expectations of the back-office API run in the back-office CI.

## Output
Endpoint inventory table, issues by severity with `path:line`, spec diff, and tests added.
