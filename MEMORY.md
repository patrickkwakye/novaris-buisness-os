# NOVARIS Project Memory

Last updated: 2026-12-07

## Product identity

NOVARIS Business OS is a local-first, multi-industry POS and business-management platform for:
- Pharmacy
- Supermarket and grocery
- Cosmetics and beauty retail
- Wholesale and distribution

The shared platform includes POS, products, inventory, procurement, suppliers, payments, customer and supplier accounts, accounting, documents, tax adapters, reporting, user access, multi-company/branch/warehouse support, offline operation and optional AI.

## Non-negotiable architecture decisions

- Local-first: the local business server is the authority for local transactions.
- Cloud is optional and must not be required for core local checkout.
- Modular monolith first; do not prematurely split business modules into microservices.
- Backend: ASP.NET Core.
- Frontend: React + TypeScript.
- Desktop POS: Tauri.
- Central database: PostgreSQL.
- Terminal persistence: SQLite.
- Identity: local-capable Keycloak, pending proof-of-concept.
- Development deployment: Docker Compose.
- Monorepo.
- Accounting: double-entry, immutable posted journals and correction by reversal.
- Inventory: authoritative stock ledger; balances are projections.
- Payments: initiation, verification, settlement, reversal and reconciliation are separate states.
- Offline synchronisation: durable outbox, idempotency, explicit conflict handling; never use last-write-wins for financial or stock records.
- Industry modules reuse shared catalogue, inventory, procurement, payment, accounting and document engines.
- AI is an advisory/intelligence layer. It cannot bypass permissions or autonomously post consequential financial transactions.

## Customer Scan & Shop

Customer scans store QR, opens a PWA, scans barcodes, views validated local product and price information, builds a basket and submits an order. A sales representative accepts, picks and fulfils the order. Cash, MoMo and split cash/MoMo are supported as payment methods in the product design.

The server validates prices, tax, discounts and stock. Cash requires authorised receipt confirmation. MoMo must be verified through provider integration or a controlled auditable fallback. A screenshot or typed reference alone is not proof of payment.

## Industry-specific requirements

### Pharmacy
Batch/lot, expiry, FEFO, recall, prescription controls, pharmacist authorisation, controlled medicine records, quarantine, disposal and purchase/dispensing audit. Restricted products must not bypass pharmacist authorisation.

### Supermarket
PLU, variable-weight products, scales, perishables, labels, promotions, coupons, loyalty, multiple lanes, shrinkage and wastage.

### Cosmetics
Variants, shades, colours, sizes, brands, bundles, commissions and batch/expiry where applicable.

### Wholesale
Carton/pack/unit conversions, customer-specific pricing, tiered prices, bulk orders, credit limits and multiple warehouses.

## Ghana and global compliance

Ghana is an initial target market, but the platform should support jurisdiction-specific tax and compliance adapters. Do not hardcode tax rates or claim GRA certification. Validate current GRA and other regulator requirements before production.

## Project governance

Mandatory project-control files:
- `MEMORY.md`
- `BUILD_STATUS.md`
- `IMPLEMENTATION_BACKLOG.md`
- `DECISIONS.md`

Keep statuses evidence-based. Distinguish designed, implemented, tested and verified. Never claim generated code is tested unless tests were run and results recorded.

## First implementation vertical slice

Register business and branch → create users and roles → create products/barcodes → receive stock → complete POS sale → record cash/payment → update stock ledger → create balanced accounting journal → issue receipt → test offline operation → reconnect and reconcile → report.

## Current baseline

R0.11 architecture baseline and repository bootstrap. The current code scaffold is not a working POS/ERP product. See `BUILD_STATUS.md`.
