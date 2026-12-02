---
name: production-release
description: Plan and execute a safe production release of a web system: environments, CI/CD, migrations, smoke tests, monitoring, rollback, backups, go-live runbook. Use when asked how to deploy, go live, release, or roll back.
---

# Production release

## Environments
local -> dev -> staging (production-like, sandbox payments) -> production (live payments). Separate DB, secrets, domains, third-party keys. No production data in lower environments (or anonymize).

## Pipeline gates (in order)
lint/type-check -> unit -> integration (DB container) -> build -> dependency review + CodeQL + secret scan -> deploy to staging -> E2E smoke -> manual approval -> deploy to production -> post-deploy smoke -> monitor.

## Database changes
- Expand/contract: add new columns/tables first (backward compatible), deploy code, backfill, then remove old.
- Take a backup/snapshot immediately before production migrations.
- Never ship a migration that cannot run while old code is still serving traffic.

## Go-live essentials
- DNS/TLS ready, www/non-www redirect, HTTPS only, HSTS.
- Transactional email: SPF, DKIM, DMARC; test deliverability.
- Payment provider in live mode; webhook URL registered and signature secret set; one real low-value purchase + refund.
- Robots/sitemap/analytics/cookie consent; legal pages published; custom 404/500.
- Error tracking, uptime monitor, alerts to a real channel with an owner.
- Backup verified by an actual restore into a scratch environment.
- Rollback plan rehearsed on staging.

## Rollback
Define trigger criteria (error rate, failed payments, checkout drop) and the exact steps: redeploy previous tag, feature-flag off, DB restore or forward-fix decision.

## Post-launch (first week)
Daily review of errors, payment failures, order-vs-payment reconciliation, stock discrepancies, performance, support tickets.

Use `docs/go-live-runbook.md` as the template.
