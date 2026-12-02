# Go-live runbook (template)

Fill in each step with the real command, owner, expected result and rollback.

## 0. Roles
- Release owner: ____
- Approver: ____
- On-call after launch: ____
- Communication channel: ____

## 1. T-14 to T-7 days
- [ ] Production-readiness audit: all P0 closed ([checklist](production-readiness-checklist.md))
- [ ] Staging mirrors production; full E2E passes
- [ ] Load test passed
- [ ] Backup restore drill completed and timed
- [ ] Legal pages, cookie consent, accessibility statement published
- [ ] Payment provider live account approved; webhook endpoint configured
- [ ] DNS TTL lowered; TLS certificate ready
- [ ] Email domain: SPF, DKIM, DMARC verified

## 2. T-1 day
- [ ] Code freeze; release tag created (vX.Y.Z)
- [ ] Fresh DB snapshot taken and verified
- [ ] Monitoring dashboards and alerts live; alert test fired
- [ ] Rollback steps rehearsed on staging

## 3. Cutover
| # | Step | Owner | Command / action | Expected result | Rollback |
|---|------|-------|------------------|-----------------|----------|
| 1 | Snapshot DB | | | Snapshot id recorded | n/a |
| 2 | Run DB migrations (backward compatible) | | | Applied, app still serves | Forward-fix or restore |
| 3 | Deploy back-office + API | | | Health OK | Redeploy previous tag |
| 4 | Deploy storefront | | | Health OK | Redeploy previous tag |
| 5 | Switch DNS / traffic | | | Site on production | Revert DNS |
| 6 | Smoke tests | | | All pass | Roll back if any P0 fails |

## 4. Smoke tests (production)
- [ ] Home, category, product pages load over HTTPS
- [ ] Search and filter
- [ ] Add to cart, checkout, live payment of a minimal amount, confirmation email received
- [ ] Order visible in back-office; refund it; refund reflected at provider
- [ ] Admin: update stock; storefront reflects it
- [ ] Webhook received and processed once
- [ ] Health endpoints, error tracker receives a test event

## 5. Rollback criteria (any of)
- Payment failure rate above ____% for 10 minutes
- Checkout error rate above ____%
- Any data-integrity issue (oversold stock, paid orders missing)
- P0 security issue

Rollback: redeploy previous tag, feature flag off, decide DB restore versus forward-fix, announce on the channel.

## 6. First week
- Daily: errors, payment failures, reconciliation (payments vs orders), stock discrepancies, latency, support requests.
- Day 3 and day 7: review and list fixes.

## 7. Incident basics
- Severity levels, who is paged, status communication to customers, post-incident review within 5 days.
