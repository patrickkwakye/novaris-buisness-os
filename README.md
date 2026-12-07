# NOVARIS Business OS

**R0.11 Architecture Baseline — Repository Bootstrap**

NOVARIS is a local-first, multi-industry business operating system for pharmacies, supermarkets, cosmetics retailers and wholesalers. It provides shared POS, inventory, procurement, payments, accounting, documents, reporting and optional AI capabilities.

> **Project status:** Architecture and repository baseline. This repository bootstrap is not a production-ready POS/ERP implementation. Features must not be represented as implemented until code, tests and acceptance evidence exist.

## Product principles

1. Local business operations must not depend on continuous internet access.
2. The local business server is authoritative for local transactions.
3. PostgreSQL is the central business database; SQLite is terminal persistence.
4. Financial records use double-entry accounting and immutable posted journals.
5. Inventory changes are recorded through a stock ledger.
6. Payment initiation, verification, settlement and reconciliation are distinct states.
7. Industry modules extend shared engines rather than duplicating them.
8. Cloud services are optional extensions, not prerequisites for core checkout.
9. AI provides evidence-based recommendations; it does not bypass authorisation or post financial records autonomously.
10. Security, auditability, backup and recovery are release requirements.

## Initial technology baseline

| Layer | Baseline |
|---|---|
| Backend | ASP.NET Core / .NET |
| Frontends | React + TypeScript |
| Desktop POS | Tauri |
| Central database | PostgreSQL |
| POS local persistence | SQLite |
| Identity | Locally deployable Keycloak, subject to proof-of-concept |
| Deployment | Docker Compose for development and supported local-server profiles |
| API | Versioned REST with OpenAPI |
| Architecture | Modular monolith |
| Repository | Monorepo |

Exact runtime and package versions must be pinned and reviewed in the first implementation pull request. Do not install floating `latest` dependencies in production.

## Repository map

- `MEMORY.md` — durable product and architecture context.
- `BUILD_STATUS.md` — evidence-based implementation status.
- `IMPLEMENTATION_BACKLOG.md` — prioritised work and dependencies.
- `DECISIONS.md` — approved architecture decisions.
- `docs/` — product, architecture, compliance, operations and testing specifications.
- `backend/` — ASP.NET Core solution.
- `apps/` — POS and web applications.
- `modules/` — business-domain modules and industry extensions.
- `integrations/` — payment, tax, hardware and messaging adapters.
- `database/` — migrations, seed data and database scripts.
- `infrastructure/` — local deployment, identity, monitoring and backup assets.
- `tests/` — automated test projects and test specifications.
- `.github/` — CI, security workflows and contribution templates.

## Development status

The current bootstrap includes architecture documents, governance files, a minimal API health-check scaffold and development infrastructure. It does **not** implement sales, inventory, accounting, payments, synchronisation, GRA fiscalisation or production identity.

See `BUILD_STATUS.md` before starting work.

## Getting started

### Prerequisites

- Git
- .NET SDK matching `global.json`
- Node.js LTS and npm
- Docker Desktop or Docker Engine with Compose
- A code editor such as Visual Studio Code or Visual Studio

### Start development dependencies

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
```

This starts the development PostgreSQL service. Keycloak is intentionally not enabled until its realm, client, local-login and offline behaviour are configured and tested.

### Run the API scaffold

```bash
dotnet restore backend/Novaris.sln
dotnet run --project backend/Novaris.Api/Novaris.Api.csproj
```

Open `/health` on the local API address to verify the scaffold process is running. This endpoint is not a complete readiness check.

### Run tests

```bash
dotnet test backend/Novaris.sln
```

The initial solution contains only a minimal scaffold. A successful build does not mean business functionality is implemented.

## AI coding assistant

Read `AGENTS.md` before using an AI coding assistant. The full reusable prompt is in `docs/AI_CODING_ASSISTANT_MASTER_PROMPT.md` and the delivery process is in `docs/DEVELOPMENT_WORKFLOW.md`.

## Engineering workflow

1. Read `MEMORY.md`, `BUILD_STATUS.md`, `DECISIONS.md` and the relevant backlog item.
2. Work on one bounded backlog item.
3. Define acceptance tests before or alongside implementation.
4. Implement server-side validation and authorisation.
5. Add migrations where required.
6. Add automated tests.
7. Run build, tests and security checks.
8. Update the project-control documents with evidence.
9. Submit a pull request using `.github/PULL_REQUEST_TEMPLATE.md`.

## Legal and compliance notice

Ghana tax, GRA e-invoicing/fiscalisation, pharmacy, privacy and payment-provider requirements must be validated against current official requirements before production use. This repository makes no certification or regulatory-compliance claim.
