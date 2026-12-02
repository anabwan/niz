## What and why


## Type
- [ ] Feature  - [ ] Bug fix  - [ ] Refactor  - [ ] DB migration  - [ ] API change  - [ ] Config/infra

## Checklist
- [ ] Tests added/updated (bug fixes include a regression test)
- [ ] No secrets, tokens, or personal data in code, logs, or fixtures
- [ ] Prices/totals computed server-side; money not in floating point
- [ ] Stock/order/payment changes are transactional and idempotent
- [ ] API changes are backward compatible within the version; OpenAPI updated
- [ ] DB migration is versioned, safe to run with old code serving traffic, and has a rollback note
- [ ] Authorization checked per resource (no IDOR)
- [ ] Docs/runbook updated if operations change

## How to verify


## Rollback plan
