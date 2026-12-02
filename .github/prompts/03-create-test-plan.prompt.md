---
description: Create a test plan and generate the tests (unit, integration, API, E2E, concurrency) for the shop.
agent: qa-engineer
---

1. Read [docs/test-strategy.md](../../docs/test-strategy.md) and the skill `ecommerce-testing`.
2. Detect the stack and existing tests; reuse existing tooling.
3. Write `docs/reports/test-plan.md`: test pyramid, coverage gaps, and the minimum set required to go live.
4. Show me the plan, then implement it in small batches: first pricing/stock/order-state logic, then API tests, then E2E for the critical journeys.
5. Run the tests after each batch and fix flakiness. Report results as a table.

Do not use production data or live payment keys.
