# Architecture Decision Register

This file records durable decisions. Amendments require a new decision entry; do not silently rewrite history.

## ADR-001 — Local-first deployment

**Status:** APPROVED

The local business server is authoritative for local operations. Cloud is optional and may provide backup, subscriptions, remote analytics and AI services. Core checkout must not require cloud connectivity.

## ADR-002 — Modular monolith

**Status:** APPROVED

Begin with a modular monolith and enforce domain boundaries in code. Split services only when measured scale, deployment independence or team ownership justifies the operational cost.

## ADR-003 — Technology baseline

**Status:** APPROVED

ASP.NET Core backend, React/TypeScript frontends, Tauri desktop POS, PostgreSQL central database, SQLite terminal persistence, Docker Compose deployment and a monorepo.

Exact supported versions are to be pinned in the implementation baseline.

## ADR-004 — Local identity

**Status:** APPROVED, proof-of-concept required

Use a locally deployable identity provider. Keycloak is the preferred candidate. Core local authentication and authorisation must work without an external cloud identity provider.

## ADR-005 — Accounting system of record

**Status:** APPROVED

Use double-entry accounting. Posted journals are immutable. Corrections use reversal and replacement entries. Financial values use decimal database types.

## ADR-006 — Inventory ledger

**Status:** APPROVED

The stock ledger is authoritative. Stock balances are controlled projections. Inventory changes must be represented by traceable movements.

## ADR-007 — Payment lifecycle

**Status:** APPROVED

Initiation, pending, provider verification, manual verification, settlement, reversal, refund and reconciliation are separate states. A payment reference or screenshot alone is not proof of settlement.

## ADR-008 — Offline event processing

**Status:** APPROVED

Use terminal SQLite persistence and a durable outbox. The server uses idempotency and explicit reconciliation. Never use last-write-wins for financial or inventory conflicts.

## ADR-009 — Shared industry engines

**Status:** APPROVED

Pharmacy, supermarket, cosmetics and wholesale are extensions of shared catalogue, inventory, procurement, payments, accounting and document engines.

## ADR-010 — AI boundaries

**Status:** APPROVED

AI is an advisory and intelligence layer. It must obey user permissions, provide provenance and uncertainty, and require human approval for consequential actions. It cannot autonomously post journals or bypass regulated workflows.

## ADR-011 — Jurisdiction-specific compliance

**Status:** APPROVED

Tax and fiscalisation are jurisdiction adapters. Tax rates and legal rules must be effective-dated and validated against current official requirements. No compliance certification is implied by architecture.

## ADR-012 — Monorepo

**Status:** APPROVED

Use one repository for backend, applications, shared contracts, integrations, infrastructure, tests and project documentation.

## ADR-013 — Two deployment profiles

**Status:** APPROVED

Support a single-business local installation and a managed multi-tenant installation. Both share domain logic and contracts but have explicitly separated provisioning, infrastructure and security boundaries.

## ADR-014 — Evidence-based completion

**Status:** APPROVED

A feature is complete only when implementation, tests, documentation and acceptance evidence exist. Generated scaffolding is not equivalent to a working feature.
