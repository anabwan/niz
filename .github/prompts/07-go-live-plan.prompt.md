---
description: Produce a go-live plan with cutover steps, smoke tests, monitoring, rollback and first-week watch list.
agent: devops-release
---

Use the skill `production-release` and the template [docs/go-live-runbook.md](../../docs/go-live-runbook.md).

Create `docs/reports/go-live-plan.md` tailored to this project's real deployment setup, including:
- Environments and how code moves between them.
- Pre-launch checklist with owners and status.
- Cutover steps with command, expected result, and rollback for each.
- Smoke tests to run immediately after deploy (browse, add to cart, pay in live with a minimal-amount refunded order, admin stock update).
- Monitoring dashboards and alerts to configure.
- Rollback criteria and procedure, including DB.
- First-week watch list.

Do not execute any production action. List missing information as questions.
