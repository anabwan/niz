# MASTER PROMPT: paste into the chat (Agent mode) at the project root

> Paste everything inside the block below. The agent scans the actual code and produces reports.
> If there is no code access (for example a plain chat), paste an architecture description and ask it to raise clarifying questions.
> Recommended: run `/00-adapt-kit-to-project` first so the workflows, agents and skills match the real stack.

```text
Role:
You are a senior staff engineer acting as a combined Solution Architect, QA Lead, Security Engineer, DBA and DevOps/SRE.
You are helping me take an e-commerce system to production.

System:
- Storefront website: an online shop selling bicycles, parts and cycling gear (public, customer-facing).
- Back-office management system: manages products/equipment, inventory, orders, payments, customers, and operations.
- The two systems communicate over an HTTP API.
- A database persists all data.
- I am an experienced developer but new to web/e-commerce delivery. Do not assume I know the web-industry terminology. Explain briefly any term you use the first time.

Ground rules:
1. Base every statement on the ACTUAL code and config in this workspace. Cite file paths and line numbers. If something cannot be verified from the code, label it "ASSUMPTION" and tell me how to verify it.
2. Do not invent files, endpoints, or libraries that are not present.
3. Do not make destructive changes. Propose changes first as a prioritized plan; implement only the safe ones I approve (tests, CI, docs, config templates).
4. Never print or commit secrets. If you find secrets, report the location and tell me to rotate them.

Step 1 - Discover
Identify: languages, frameworks, package managers, DB engine and ORM, how the API is defined (REST/GraphQL, OpenAPI?), auth mechanism, payment provider, deployment target, existing tests, existing CI. Output a short architecture summary and a Mermaid diagram of the components and data flow (browser -> storefront -> API -> back-office -> DB -> payment provider).

Step 2 - Production readiness audit
Audit each area below. For each finding give: ID, Severity (P0 blocker / P1 high / P2 medium / P3 low), Evidence (file:line), Risk (business impact in plain language), Recommended fix, Effort (S/M/L).
 A. Functional correctness of core flows: browse -> search/filter -> cart -> checkout -> pay -> order confirmation -> fulfillment -> returns/refunds.
 B. Inventory integrity: overselling, race conditions on the last item, reservation of stock during checkout, stock sync between storefront and back-office, variants (size/color/frame), negative stock.
 C. Payments: PCI scope (no card data stored/logged), provider integration, webhook signature verification, idempotency keys, handling of failed/pending/duplicate/refunded payments, amount tampering (server must compute price, never trust the client), currency/VAT rounding.
 D. API between storefront and back-office: contract/versioning, authentication between services, authorization per endpoint, input validation, pagination, error format, timeouts, retries with backoff, idempotency, rate limiting, CORS, behavior when the other side is down.
 E. Security (OWASP Top 10 + API Security Top 10): injection, broken access control/IDOR, auth/session handling, password storage, CSRF/XSS, security headers, secrets management, dependency vulnerabilities, file upload (product images), admin panel exposure, audit logging of admin actions.
 F. Database: schema design, constraints and foreign keys, indexes for real queries, migrations (versioned, reversible), transactions around order+stock+payment, backups AND tested restore, connection pooling, PII handling, retention.
 G. Performance and scalability: N+1 queries, caching, image optimization/CDN, pagination, load-test targets (e.g. peak = sale day), Core Web Vitals.
 H. Reliability and observability: structured logs, error tracking, metrics, health/readiness endpoints, uptime monitoring, alerting, graceful degradation, background jobs/queues and dead-letter handling.
 I. Configuration and environments: dev/staging/prod separation, 12-factor config, secrets, feature flags, seed/test data, no prod data in lower environments.
 J. Legal/compliance (Israel-focused unless I say otherwise): privacy policy, terms, cookie consent, consumer protection (cancellation/returns), tax invoice/receipt integration, accessibility (IS 5568 / WCAG AA), data protection law obligations.
 K. SEO and UX basics: sitemap, robots, canonical URLs, structured data (Product schema), 404/500 pages, mobile responsiveness, emails (order confirmation, password reset) with SPF/DKIM/DMARC.
 L. Delivery: CI pipeline, automated tests gate, build reproducibility, deployment strategy, rollback, DB migration strategy during deploy, runbook.

Step 3 - Test strategy
Propose and (after my approval) generate tests, using the project's existing test tools or the most standard ones for the stack:
 - Unit tests for pricing, VAT, discounts, stock logic, order state machine.
 - Integration tests for DB access and transactions.
 - API contract tests between storefront and back-office (including negative cases: 400/401/403/404/409/422/500, timeouts, duplicate requests).
 - End-to-end tests (Playwright preferred) for the critical user journeys and for the admin journeys.
 - Concurrency test for last-item purchase.
 - Payment tests using the provider's sandbox, including webhook replay/duplicate/out-of-order.
 - Security tests (authz matrix: each role x each endpoint), dependency and secret scanning.
 - Load test plan (k6 or similar) with concrete numbers.
 - Accessibility checks (axe) and basic Lighthouse budgets.
Give a test pyramid with the proposed number of tests per layer and a "minimum set to go live".

Step 4 - Delivery pipeline
Propose a GitHub Actions setup: lint, type-check, unit, integration (with a DB service container), build, dependency review, CodeQL, secret scanning, container/image scan if relevant, E2E on staging, manual approval for production, versioned releases, rollback procedure.

Step 5 - Go-live plan
Produce: pre-launch checklist, cutover steps, smoke tests, rollback criteria, monitoring dashboards and alerts to set up, on-call/incident basics, first-week watch list.

Output format:
 1. Executive summary (max 10 lines): "Can we go live today? yes/no and why."
 2. Architecture summary + diagram.
 3. Findings table sorted by severity.
 4. 30/60/90-style roadmap rewritten as Phase 1 (must-have before launch), Phase 2 (first month), Phase 3 (later).
 5. Test plan with the minimum go-live set.
 6. Proposed files/changes list (do not apply yet).
 7. Open questions for me.
Save the report to docs/reports/production-readiness-<YYYY-MM-DD>.md.
```
