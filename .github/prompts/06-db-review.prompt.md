---
description: Review the database: schema, constraints, indexes, migrations, transactions around orders and stock, backups and restore.
agent: agent
---

Review the database layer of this e-commerce system.

Check:
- Schema: normalization, foreign keys, NOT NULL, unique and check constraints (e.g. stock >= 0), money types, timestamps, soft deletes.
- Indexes versus the actual queries in code (search, filters, order lookup, stock lookup). Find N+1 patterns.
- Transactions and locking in: checkout, payment confirmation, refund, stock adjustment, cancel. Identify race conditions and overselling.
- Migrations: tool, versioning, reversibility, safe-deploy approach (expand/contract), seed data.
- Data protection: PII columns, encryption, retention, deletion/export for privacy requests, DB user privileges, network exposure.
- Backup and restore: existence, frequency, retention, tested restore procedure, RPO/RTO targets.
- Connection pooling, timeouts, and environment separation.

Output `docs/reports/db-review.md` with findings (severity, `path:line`, fix) and proposed migrations. Do not run anything against a real database.
