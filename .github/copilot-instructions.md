# Project instructions (loaded automatically by Copilot)

## Context
E-commerce for bicycles and cycling equipment, made of:
- Storefront (public website).
- Back-office (inventory, equipment, orders, payments, customers).
- Both communicate over an HTTP API and persist data in a database.

The developer is experienced but new to e-commerce delivery. Explain web/e-commerce terms briefly on first use.

## General rules
- Ground answers in the actual code. Cite `path:line`. Mark unverifiable claims as ASSUMPTION.
- Prefer small, reviewable changes. Do not refactor unrelated code.
- Never print, log, or commit secrets, tokens, or personal data. Use environment variables and `.env.example`.
- Ask before destructive actions (dropping data, force push, deleting files, running against production).
- Never run anything against a production database or production payment account.

## E-commerce invariants (must hold in all code)
- The server computes prices, discounts, VAT and totals. Never trust amounts sent by the client.
- Money uses integer minor units (agorot/cents) or a decimal type. Never floating point.
- Stock changes happen inside a DB transaction with a row lock or atomic conditional update; stock cannot go negative.
- Order state is an explicit state machine (e.g. pending -> paid -> fulfilled -> shipped -> delivered; cancelled/refunded). Invalid transitions are rejected.
- Payment webhooks verify the signature, are idempotent, and tolerate duplicates and out-of-order delivery.
- State-changing API calls accept an idempotency key.
- No card data is stored or logged (use the payment provider's hosted fields/redirect).

## API rules
- Versioned (`/v1/...`), documented with OpenAPI, consistent error shape (code, message, details, requestId).
- Authenticate every call between services; authorize per resource (prevent IDOR).
- Validate input at the boundary; set timeouts, retries with exponential backoff and jitter on clients; paginate lists.
- Backwards-compatible changes only within a version.

## Database rules
- All schema changes via versioned migrations that are reviewed and, where feasible, reversible.
- Foreign keys, NOT NULL, unique constraints and indexes for real query patterns.
- Backups are automated and a restore is tested.

## Testing rules
- New logic ships with tests. Bug fixes ship with a regression test.
- Critical flows covered by E2E: browse, cart, checkout, pay, order confirmation, admin stock update, refund.
- Tests must be deterministic: no dependence on real time, network, or production data.

## Security rules
- Follow OWASP Top 10 and OWASP API Security Top 10.
- Hash passwords with Argon2id or bcrypt; enforce HTTPS, secure cookies, CSRF protection and security headers.
- Log admin actions in an audit trail.

## Legal (Israel, unless stated otherwise)
Privacy policy, terms, cookie consent, consumer cancellation rights, tax invoice, and accessibility (IS 5568 / WCAG AA) are launch requirements, not nice-to-haves.

## Project facts
<!-- Filled in by /00-adapt-kit-to-project. Until then, detect the stack from the code. -->
- Stack: TODO
- Apps and paths: TODO
- Install / lint / test / build commands: TODO
- Database and migrations: TODO
- API style and spec location: TODO
- Payment provider: TODO
- Deploy target: TODO
