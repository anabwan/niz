---
description: Discover the stack and architecture of the project and produce a project map with a diagram.
agent: agent
---

Scan this workspace and produce `docs/reports/00-project-map.md`.

Include, with `path:line` evidence:
- Languages, frameworks, package managers, runtime versions.
- Storefront vs back-office: where each lives, how they are built and run.
- API: style (REST/GraphQL), routes list, auth, OpenAPI presence.
- Database: engine, ORM, migrations tool, main tables/entities (products, variants, inventory, orders, order items, payments, customers, users/roles).
- Payment provider and webhooks.
- Existing tests, CI, Docker/deploy config, env var usage.
- A Mermaid diagram: browser -> storefront -> API -> back-office -> DB -> payment provider / email / storage.
- A "what I could not determine" list and questions for the developer.

Do not modify source code.
