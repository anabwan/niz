# Production readiness checklist (e-commerce: storefront + back-office + API + DB)

Mark each item: `[x]` done, `[ ]` open, `N/A` with reason. P0 items block launch.

## A. Core flows (P0)
- [ ] Browse, search, filter, product page with variants (size/color)
- [ ] Cart: add/remove/update, persists across sessions, handles out-of-stock
- [ ] Checkout: guest and registered, address, shipping method and cost, coupon
- [ ] Payment success, decline, pending, 3-D Secure, cancel
- [ ] Order confirmation page and email
- [ ] Order history, order status tracking
- [ ] Returns, cancellations, refunds (full/partial)

## B. Inventory (P0)
- [ ] Stock per variant (SKU), never negative (DB constraint)
- [ ] Atomic decrement or row lock; last-item race tested
- [ ] Reservation window during checkout and release on expiry
- [ ] Single source of truth for stock; storefront and back-office stay in sync
- [ ] Low-stock alerts, stock adjustment audit trail with reason

## C. Payments (P0)
- [ ] Hosted fields/redirect; no card data stored or logged
- [ ] Server computes price, discount, VAT, shipping, total
- [ ] Webhook: signature verified, idempotent, handles duplicate and out-of-order
- [ ] Reconciliation job: payments vs orders (paid-but-no-order, order-but-no-payment)
- [ ] Refund flow tested in sandbox and once in live
- [ ] Money stored as integer minor units or decimal; rounding rules documented
- [ ] Tax invoice / receipt generated or integrated

## D. API (P0/P1)
- [ ] OpenAPI spec matches code; versioned (`/v1`)
- [ ] AuthN between services; AuthZ per resource; no IDOR
- [ ] Idempotency keys on create order/payment/refund
- [ ] Validation, pagination, rate limiting, CORS locked down
- [ ] Timeouts, retries with backoff and jitter, circuit breaker
- [ ] Behavior defined when back-office is down
- [ ] Consistent error format with requestId

## E. Security (P0)
- [ ] OWASP Top 10 and API Security Top 10 reviewed
- [ ] Passwords hashed with Argon2id or bcrypt; admin MFA
- [ ] HTTPS everywhere, HSTS, secure/HttpOnly/SameSite cookies, CSRF protection
- [ ] CSP and security headers
- [ ] Secrets only in env/secret store; none in repo or history (rotate if found)
- [ ] File upload validation (product images)
- [ ] Admin panel protected and audit-logged
- [ ] Dependencies scanned; lockfiles committed
- [ ] Brute-force/login rate limiting

## F. Database (P0/P1)
- [ ] Foreign keys, NOT NULL, unique and check constraints
- [ ] Indexes for real queries; no N+1 in hot paths
- [ ] Versioned migrations; safe to deploy with old code running
- [ ] Transactions around order + stock + payment
- [ ] Automated encrypted backups; restore tested; RPO/RTO defined
- [ ] DB not publicly reachable; least-privilege app user
- [ ] Connection pooling and timeouts

## G. Performance (P1)
- [ ] Image optimization (WebP/AVIF, responsive sizes), CDN
- [ ] Caching for catalog; cache invalidation on stock/price change
- [ ] Load test at 3-5x expected peak; thresholds met
- [ ] Core Web Vitals acceptable on mobile

## H. Operations (P0/P1)
- [ ] Structured logs with requestId; no PII/secrets in logs
- [ ] Error tracking
- [ ] Health and readiness endpoints
- [ ] Uptime monitoring and alerts to a real channel with an owner
- [ ] Business metrics: orders/hour, payment failure rate, checkout drop-off
- [ ] Background jobs: retry, dead-letter, monitoring
- [ ] Incident process and contact list

## I. Environments and delivery (P0/P1)
- [ ] dev / staging / production separated (DB, secrets, keys, domains)
- [ ] CI gates: lint, tests, build, dependency review, CodeQL, secret scan
- [ ] Deploy with manual approval; tagged releases
- [ ] Rollback rehearsed, including DB
- [ ] `.env.example` maintained; no prod data in staging

## J. Legal and compliance, Israel (P0)
- [ ] Privacy policy; data protection obligations (Privacy Protection Law, database registration if applicable)
- [ ] Terms of use / sale
- [ ] Consumer Protection Law: cancellation right (up to 14 days for distance sales, with legal exceptions), clear price including VAT, delivery terms, business details
- [ ] Cookie consent (analytics/marketing before consent: off)
- [ ] Tax invoice/receipt per Israeli requirements
- [ ] Accessibility: IS 5568 / WCAG 2.0-2.1 AA, accessibility statement
- [ ] Marketing emails/SMS: opt-in and unsubscribe (spam law)

> Not legal advice. Confirm with an accountant and a lawyer.

## K. SEO and communications (P2)
- [ ] sitemap.xml, robots.txt, canonical URLs, Product structured data
- [ ] Custom 404/500 pages, redirects
- [ ] Transactional emails: SPF, DKIM, DMARC; templates for confirmation, shipping, reset password

## L. Go-live (P0)
- [ ] Smoke tests pass on production after deploy
- [ ] One live low-value purchase and refund completed
- [ ] Monitoring watched for the first 72 hours
