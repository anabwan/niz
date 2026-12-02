---
name: ecommerce-testing
description: Design and write tests for an e-commerce system: pricing/VAT, inventory races, order state machine, payments sandbox and webhooks, authorization matrix, E2E journeys, load and accessibility. Use when asked what tests are needed or to create tests for a shop.
---

# E-commerce testing

## Test pyramid (target proportions)
- Unit ~60%: pricing, VAT, discounts, rounding, stock calculations, order state machine, validators.
- Integration ~25%: repositories with a real test DB (container), transactions, migrations apply cleanly from empty and from previous version.
- API/contract ~10%: every endpoint with positive and negative cases; schema validated against OpenAPI.
- E2E ~5%: only the critical journeys.

## Critical E2E journeys (Playwright preferred)
Customer: search and filter -> product page with variant -> cart -> checkout -> pay (sandbox) -> confirmation email -> order history.
Guest checkout, coupon, out-of-stock behavior, address/shipping selection.
Admin: login -> add product with variants and images -> update stock -> change price -> see order -> fulfill -> refund.
Cross-system: stock changed in back-office is reflected in storefront; order placed in storefront appears in back-office.

## Must-have specific tests
- Concurrency: N parallel purchases of stock=1 produce exactly one success.
- Idempotency: same request with same key twice yields one order/charge.
- Webhooks: duplicate, delayed, out-of-order, invalid signature.
- Price tampering: client sends a different price/total; server ignores it.
- Authorization matrix: role x endpoint table, including IDOR (user A reads user B's order).
- Failure injection: payment provider timeout, back-office down, DB connection lost mid-checkout.
- Rounding: totals with VAT on multiple lines equal the invoice total.
- Migrations: up on a copy of realistic data; down where supported.

## Non-functional
- Load (k6): define scenarios (browse 70%, cart 20%, checkout 10%), peak target, p95 latency and error-rate thresholds.
- Accessibility: axe on key pages; keyboard navigation of checkout.
- Visual/responsive: mobile viewport smoke.
- Security: dependency audit, secret scan, ZAP baseline against staging only.

## Rules
Deterministic tests, own data, no production, no live keys, freeze time where needed.
