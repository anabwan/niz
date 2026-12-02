---
description: Full production-readiness audit of the shop (functional, inventory, payments, API, security, DB, performance, ops, legal). Produces a prioritized report.
agent: agent
---

Perform a production-readiness audit of this e-commerce system (bicycle/equipment storefront + back-office + API + DB).

Use the skill `ecommerce-production-readiness` and the checklist in [docs/production-readiness-checklist.md](../../docs/production-readiness-checklist.md).

For each finding provide: ID, Severity (P0 blocker / P1 high / P2 medium / P3 low), Evidence (`path:line`), Business risk in plain language, Recommended fix, Effort (S/M/L).

Rules:
- Base findings on the real code. Mark anything unverifiable as ASSUMPTION with how to verify.
- Do not change source code. You may create the report only.

Output: `docs/reports/production-readiness-<YYYY-MM-DD>.md` containing:
1. Verdict: can we go live today? yes/no and why (max 10 lines).
2. Findings table sorted by severity.
3. Phase 1 (before launch), Phase 2 (first month), Phase 3 (later) roadmap.
4. Open questions.
