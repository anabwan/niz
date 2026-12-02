# Test strategy

## Layers
| Layer | Scope | Tools (examples) | Runs |
|-------|-------|------------------|------|
| Unit | Pricing, VAT, discounts, stock math, order state machine, validators | Vitest/Jest, pytest, xUnit, JUnit | Every commit |
| Integration | Repositories, transactions, migrations against a real DB container | Testcontainers, CI service container | Every PR |
| API / contract | Each endpoint, auth, errors, OpenAPI conformance, idempotency | Supertest, httpx, Schemathesis, Pact | Every PR |
| E2E | Critical customer and admin journeys | Playwright | PR (smoke) + nightly on staging |
| Concurrency | Last-item purchase, duplicate webhooks, double submit | Custom parallel tests | Every PR |
| Load | Peak traffic, checkout under stress | k6 | Before launch and before sales |
| Security | Dependency audit, SAST, secrets, authz matrix, ZAP baseline on staging | CodeQL, gitleaks, OWASP ZAP | Every PR / weekly |
| Accessibility | Key pages and checkout | axe, Lighthouse | PR / nightly |

## Minimum set required to go live
1. Unit: pricing/VAT/discount/rounding, stock decrement, order state transitions (valid and invalid).
2. Integration: checkout transaction rolls back fully on failure; migrations apply on empty DB and on a copy of realistic data.
3. API: every endpoint has a happy path, an unauthenticated case, and a wrong-role case; IDOR checks on orders and customers.
4. Concurrency: N parallel buyers for stock = 1 produce exactly one order.
5. Payments (sandbox): success, decline, duplicate webhook, invalid signature, refund.
6. E2E: guest checkout, registered checkout, admin updates stock and storefront reflects it, admin refunds.
7. Load: one run at agreed peak, p95 under threshold, error rate under 1%.
8. Security: no high/critical dependency vulnerabilities, no secrets in repo, authz matrix passes.

## Suggested load targets (adjust to real expectations)
- Scenario mix: browse 70%, search 15%, cart 10%, checkout 5%.
- Thresholds: p95 < 800 ms for catalog pages, p95 < 1500 ms for checkout, error rate < 1%.
- Peak = at least 3x the busiest day you expect.

## Test data rules
- Seed deterministic data per test; clean up after.
- Payment provider test mode only; test card numbers from provider docs.
- Never copy production data to lower environments without anonymization.

## Manual exploratory checklist (before each release)
- Mobile Safari and Chrome on a real phone: full purchase.
- Slow network: checkout and payment redirect return.
- Browser back button and refresh during checkout.
- Two tabs, same cart, last item.
- RTL (right-to-left) layout and non-Latin or special characters in names and addresses.
- Email rendering (order confirmation) in Gmail and Outlook.
