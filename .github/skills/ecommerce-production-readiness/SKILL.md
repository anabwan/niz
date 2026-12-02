---
name: ecommerce-production-readiness
description: Audit an e-commerce system (storefront + back-office + API + DB) for production readiness. Use when asked about going live, launch readiness, what is missing before production, or e-commerce risks like inventory, payments, VAT, legal.
---

# E-commerce production readiness

## When to use
Auditing or preparing a shop (bicycles/equipment or any retail) for launch.

## Procedure
1. Discover the stack from code (do not assume).
2. Walk the checklist in `docs/production-readiness-checklist.md` area by area.
3. For each item record: status (OK / Gap / Unknown), evidence `path:line`, severity, fix.
4. Prioritize: P0 = can lose money, data, or break the law; P1 = likely incidents; P2/P3 = quality.

## Domain knowledge for a bike/equipment shop
- Products have variants: frame size, color, wheel size, groupset; stock is per variant (SKU).
- Bundles/kits (bike + accessories) need component-level stock deduction.
- Pre-orders and backorders need explicit states.
- Warranty, serial numbers (bikes), and returns of used/opened gear are common back-office needs.
- Large/heavy shipping: shipping cost by weight/dimensions, pickup from store, assembly service.
- Seasonality: spikes on sales days; load-test for them.
- Omnichannel: if there is also a physical store/POS, stock sync between POS and web is the top inventory risk.

## Top failure modes (check each explicitly)
1. Overselling the last item.
2. Double charge / duplicate order on retry or double click.
3. Paid but order not created (webhook lost) or order created but not paid.
4. Price or VAT computed on the client.
5. Admin endpoints reachable without proper authorization.
6. Backups never restored in a drill.
7. Secrets in the repo.
8. Storefront breaks when the back-office is down.
9. Migration deployed that locks or breaks the live DB.
10. No alerting; the owner learns about outages from customers.

## Output
Follow the format requested by the invoking prompt; default to a severity-sorted table plus a phased roadmap.
