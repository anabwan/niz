---
description: Review the API contract between the storefront and the back-office; generate or update OpenAPI and contract tests.
agent: api-architect
---

Use the skill `api-integration-contract`.

1. Inventory every endpoint and who calls it. Create or update `docs/api/openapi.yaml` from the real code.
2. Review: status codes, error shape, versioning, auth between services, authorization, idempotency, pagination, timeouts/retries, behavior when the other side is down, concurrency control on stock and price.
3. Write findings to `docs/reports/api-review.md` with `path:line` evidence and severity.
4. Propose contract tests and implement them after I approve.
