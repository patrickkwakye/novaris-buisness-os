# Implementation Backlog

Priority definitions:
- `P0`: required for the first usable release or security baseline.
- `P1`: important for the first commercial release.
- `P2`: advanced capability or later enhancement.

Effort is not estimated until technical discovery and task breakdown are complete.

## R1.0 — Repository and engineering foundation

| ID | Item | Priority | Status | Dependencies |
|---|---|---|---|---|
| ENG-001 | Pin SDK and package versions | P0 | PROPOSED | None |
| ENG-002 | Establish build and CI workflows | P0 | PROPOSED | ENG-001 |
| ENG-003 | Define module boundaries and dependency rules | P0 | DESIGNED | None |
| ENG-004 | Configure local PostgreSQL development | P0 | IMPLEMENTED | None |
| ENG-005 | Establish migration and seed-data strategy | P0 | PROPOSED | ENG-004 |
| ENG-006 | Configure code formatting and static analysis | P0 | PROPOSED | ENG-001 |
| ENG-007 | Add test projects and test conventions | P0 | PROPOSED | ENG-001 |

## Identity and tenancy

| ID | Item | Priority | Status |
|---|---|---|---|
| IDN-001 | Local identity provider proof-of-concept | P0 | DESIGNED |
| IDN-002 | Tenant, company and branch model | P0 | DESIGNED |
| IDN-003 | User and role management | P0 | DESIGNED |
| IDN-004 | RBAC permission engine | P0 | DESIGNED |
| IDN-005 | ABAC tenant and branch enforcement | P0 | DESIGNED |
| IDN-006 | MFA and session lifecycle | P0 | DESIGNED |
| IDN-007 | Device registration and revocation | P0 | DESIGNED |
| IDN-008 | Separation-of-duties approvals | P0 | DESIGNED |

## Catalogue and inventory

| ID | Item | Priority | Status |
|---|---|---|---|
| INV-001 | Product and category catalogue | P0 | DESIGNED |
| INV-002 | Barcode management | P0 | DESIGNED |
| INV-003 | Units and conversions | P0 | DESIGNED |
| INV-004 | Price lists and effective dates | P0 | DESIGNED |
| INV-005 | Stock ledger | P0 | DESIGNED |
| INV-006 | Stock balance projections | P0 | DESIGNED |
| INV-007 | Warehouse and location management | P0 | DESIGNED |
| INV-008 | Batch, expiry and FEFO support | P1 | DESIGNED |
| INV-009 | Serialised inventory | P1 | DESIGNED |
| INV-010 | Stocktake and adjustment approval | P0 | DESIGNED |
| INV-011 | Transfers and reconciliation | P1 | DESIGNED |

## Sales and payments

| ID | Item | Priority | Status |
|---|---|---|---|
| POS-001 | POS checkout workflow | P0 | DESIGNED |
| POS-002 | Discount and price override controls | P0 | DESIGNED |
| POS-003 | Cash tender and cash sessions | P0 | DESIGNED |
| POS-004 | Receipt generation and printing | P0 | DESIGNED |
| POS-005 | Returns, voids and refunds | P0 | DESIGNED |
| PAY-001 | Payment state machine | P0 | DESIGNED |
| PAY-002 | Provider adapter contract | P0 | DESIGNED |
| PAY-003 | MoMo callback idempotency | P0 | DESIGNED |
| PAY-004 | Payment reconciliation | P0 | DESIGNED |
| PAY-005 | Split tender allocation | P1 | DESIGNED |

## Procurement and accounting

| ID | Item | Priority | Status |
|---|---|---|---|
| PUR-001 | Supplier master | P1 | DESIGNED |
| PUR-002 | Purchase order | P1 | DESIGNED |
| PUR-003 | Goods receipt | P1 | DESIGNED |
| PUR-004 | Three-way matching | P1 | DESIGNED |
| PUR-005 | Landed cost allocation | P2 | DESIGNED |
| ACC-001 | Chart of accounts | P0 | DESIGNED |
| ACC-002 | Journal posting engine | P0 | DESIGNED |
| ACC-003 | Balanced journal enforcement | P0 | DESIGNED |
| ACC-004 | Journal reversal workflow | P0 | DESIGNED |
| ACC-005 | AR and AP | P1 | DESIGNED |
| ACC-006 | Bank and MoMo reconciliation | P1 | DESIGNED |
| ACC-007 | Financial statements | P0 | DESIGNED |
| ACC-008 | Period close controls | P1 | DESIGNED |

## Offline, synchronisation and documents

| ID | Item | Priority | Status |
|---|---|---|---|
| SYNC-001 | SQLite terminal persistence | P0 | DESIGNED |
| SYNC-002 | Durable terminal outbox | P0 | DESIGNED |
| SYNC-003 | Server inbox and idempotency | P0 | DESIGNED |
| SYNC-004 | Conflict and exception queue | P0 | DESIGNED |
| SYNC-005 | Multi-terminal reconciliation | P0 | DESIGNED |
| DOC-001 | Document numbering | P0 | DESIGNED |
| DOC-002 | Immutable issued documents | P0 | DESIGNED |
| DOC-003 | PDF and thermal receipt rendering | P0 | DESIGNED |
| DOC-004 | Document archive and integrity | P1 | DESIGNED |
| DOC-005 | Jurisdiction compliance adapter | P0 | DESIGNED |

## Industry, platform and AI

| ID | Item | Priority | Status |
|---|---|---|---|
| IND-001 | Pharmacy extension | P1 | DESIGNED |
| IND-002 | Supermarket extension | P1 | DESIGNED |
| IND-003 | Cosmetics extension | P1 | DESIGNED |
| IND-004 | Wholesale extension | P1 | DESIGNED |
| PLT-001 | Multi-company and multi-branch | P0 | DESIGNED |
| PLT-002 | Local licence validation | P1 | DESIGNED |
| PLT-003 | Optional subscription services | P2 | DESIGNED |
| AI-001 | Validated analytics data layer | P1 | DESIGNED |
| AI-002 | Inventory recommendations | P2 | DESIGNED |
| AI-003 | Natural-language reporting | P2 | DESIGNED |
| AI-004 | AI approval and audit controls | P0 | DESIGNED |

## Release and production

| ID | Item | Priority | Status |
|---|---|---|---|
| OPS-001 | Encrypted backup | P0 | DESIGNED |
| OPS-002 | Tested restore procedure | P0 | DESIGNED |
| OPS-003 | Signed update process | P0 | DESIGNED |
| OPS-004 | Monitoring and alerting | P1 | DESIGNED |
| SEC-001 | Threat model and security tests | P0 | DESIGNED |
| SEC-002 | Dependency and container scanning | P0 | DESIGNED |
| SEC-003 | Tenant isolation testing | P0 | DESIGNED |
| SEC-004 | Penetration test and remediation | P0 | DESIGNED |
| REG-001 | Ghana tax/GRA requirements validation | P0 | DESIGNED |

## Backlog rules

- Every implementation item must have acceptance criteria.
- Break large items into reviewable tasks.
- Record dependencies and schema/API impacts.
- Do not mark items implemented because files or stubs exist.
- Do not mark items tested without recorded test evidence.
