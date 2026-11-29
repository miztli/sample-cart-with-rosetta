# ARCHITECTURE

> Purpose: technical architecture, module boundaries, workspace structure, testing, styling, SDLC how-tos.
> Content: TARGET state only. Nothing is implemented (see `agents/IMPLEMENTATION.md`). Business context: `docs/CONTEXT.md`.
> Style: terse bullets/tables, greppable headers. Files: `docs/CODEMAP.md`. Versions: `docs/TECHSTACK.md`. Deps: `docs/DEPENDENCIES.md`. Open decisions: `docs/ASSUMPTIONS.md` (IDs `A#`).

## Status

- TARGET, NOT IMPLEMENTED. Greenfield, 0 source files (2026-11-28).
- Source of target: `requirements/initial-requirements.md` "Target architecture"; SDLC choices: `gain.json`.
- Technical decisions A6-A10, A18 confirmed by user 2026-11-28. Service names `web`, `bff`, `backend` confirmed.

## Target topology

```mermaid
flowchart LR
  FIG[Figma Make file]:::design -->|Figma MCP| AG[AI agent<br/>Claude Code + Rosetta]:::tool
  AG -->|generates code| WEB
  subgraph RUNTIME[Local Docker Compose]
    subgraph WEB[web/ - Next.js Multi-Zones]
      SHELL[shell<br/>layout, header, cart badge]:::ui
      CAT[catalog zone<br/>home, product details]:::ui
      CHK[checkout zone<br/>cart, order details]:::ui
    end
    WEB -->|REST/JSON| BFF[bff/<br/>Node.js]:::bff
    BFF -->|REST/JSON, OpenAPI| BE
    subgraph BE[backend/ - Spring Boot modular monolith]
      MCAT[catalog]:::be
      MCART[cart]:::be
      MORD[order]:::be
      MPAY[payment-mock]:::be
      WRK[Temporal worker<br/>order submission saga]:::be
    end
    BE -->|start workflow| TMP[Temporal]:::infra
    TMP -->|tasks| WRK
    BE --> PG[(PostgreSQL)]:::infra
  end
  classDef design fill:#6D28D9,stroke:#C4B5FD,color:#FFFFFF
  classDef tool fill:#374151,stroke:#D1D5DB,color:#FFFFFF
  classDef ui fill:#1D4ED8,stroke:#93C5FD,color:#FFFFFF
  classDef bff fill:#047857,stroke:#6EE7B7,color:#FFFFFF
  classDef be fill:#B45309,stroke:#FCD34D,color:#FFFFFF
  classDef infra fill:#0F766E,stroke:#5EEAD4,color:#FFFFFF
  style RUNTIME fill:none,stroke:#64748B,color:#64748B
  style WEB fill:none,stroke:#3B82F6,color:#3B82F6
  style BE fill:none,stroke:#D97706,color:#D97706
  linkStyle default stroke:#64748B,stroke-width:2px
```

## Layers

| Layer | Tech (target) | Responsibility (target) | Open |
|---|---|---|---|
| Design | Figma Make file -> Figma MCP | UI design source (`gain.json` `ux_project`) | Make-file MCP support, styling/tokens A19 |
| web | Next.js Multi-Zones, TypeScript | `web/shell`: layout, header, cart badge; `web/catalog`: Home, Product details; `web/checkout`: Cart, Order details. Pages: `docs/CONTEXT.md#pages`. Only the Next.js server talks to bff (browser never does) | - |
| bff | Node.js, TypeScript | REST/JSON API for the web server, contract-first OpenAPI; aggregates backend calls per page | - |
| backend | Java 21, Spring Boot, one modular monolith | Modules `catalog`, `cart`, `order`, `payment-mock` + Temporal worker in the same app; REST/JSON, contract-first OpenAPI | Where totals are computed A1 |
| Workflow | Temporal.io | Order submission saga only (see below); nothing else in v1 | Post-payment failure policy |
| Data | PostgreSQL | Catalog, variants + stock, carts, orders; backend only. Money: decimal(10,2), USD (rules: `docs/CONTEXT.md#totals-and-money`) | Seeding A12, images A13 |

## Order submission saga

- Trigger: shopper submits cart -> bff -> backend starts Temporal workflow.
- Steps (activities in backend worker):

```mermaid
flowchart LR
  R[1 reserve stock<br/>atomic, all items]:::step --> P[2 mock payment]:::step
  P -->|ok| O[3 create order<br/>commit reservation]:::step --> C[4 clear cart]:::step
  P -->|fail| X[compensate:<br/>release reservation]:::comp
  R -->|insufficient stock| F[stop: no order,<br/>cart kept]:::comp
  classDef step fill:#B45309,stroke:#FCD34D,color:#FFFFFF
  classDef comp fill:#B91C1C,stroke:#FCA5A5,color:#FFFFFF
  linkStyle default stroke:#64748B,stroke-width:2px
```

- Reservation: atomic in Postgres (all-or-nothing for the cart). Business rule: `docs/CONTEXT.md#stock`.
- Mock payment: succeeds by default; config flag forces failure to demo compensation. Flag name: PROPOSAL `PAYMENT_MOCK_FORCE_FAIL` (env var), confirm in tech specs.
- Failure after payment (create order / clear cart): undefined; decide retry/compensation in tech specs.

## Boundaries

- Call chain is strictly web -> bff -> backend -> {Temporal, Postgres}. No layer skips.
- Only backend talks to Postgres and Temporal. Zones never call backend directly.
- Shopper identity: guest only, no shopper auth in v1; cart id in a cookie, cart persisted in Postgres. Cookie issuer (web vs bff): tech specs.
- Browser calls only its own Next.js server; only the Next.js server calls bff. bff and backend are not exposed outside the Compose network.
- Backend modules interact through module APIs, not each other's tables (modular monolith rule).

## Cross-layer foundation

- Source of truth: `docs/REQUIREMENTS/foundation/` (approved 2026-11-28). Summary only below.
- Service auth: HTTP Basic, one credential per caller (web server -> bff, bff -> backend); each layer accepts only its expected caller; no authorization server. Plain HTTP inside Compose is an accepted local risk.
- Contracts: bff and backend contract-first OpenAPI 3.1; human-reviewed before implementation; consumers use generated clients.
- Errors: `{ correlationId, errors: [{ code, description }] }` with a fixed code catalog; upstream codes (502/503/504) only from bff.
- Correlation ID: header `X-Correlation-Id`; created by web server, propagated to bff and backend, in every log line and error body.
- Resilience: timeouts browser -> web 14 s, web -> bff 12 s, bff -> backend 10 s; circuit breaker per REST integration.
- Quality gates per project: format, lint, types, complexity (<= 10, function <= 50 lines, file <= 400 lines, production code), unit + integration tests, branch coverage >= 90% (generated code excluded).

## Workspace structure

- Current: docs and state only. Map: `docs/CODEMAP.md`.
- Target layout (flat, single repo, confirmed A9):

```
web/
  shell/      Next.js zone: layout, header, cart badge (main entry, routes to zones)
  catalog/    Next.js zone: Home, Product details
  checkout/   Next.js zone: Cart, Order details
bff/          Node.js BFF
backend/      Spring Boot modular monolith (+ Temporal worker)
compose file  PROPOSAL: repo root (alt: infra/); confirm at scaffolding
```

- Rosetta layout: `docs/` (CONTEXT, ARCHITECTURE, ASSUMPTIONS, TODO, TECHSTACK, DEPENDENCIES, CODEMAP, REQUIREMENTS/), `agents/` (IMPLEMENTATION, MEMORY, init state), `plans/<FEATURE>/` (specs + plans, not yet created), `agents/TEMP/` (scratch, git-ignored).

## Configuration

- Per-environment config via env vars; `.env*` git-ignored, `.env.example` allowed (`.gitignore`).
- Environments: local only for now (`gain.json` hosting = Local, Docker Compose).
- Runtime: full stack starts with one Docker Compose command; each project also starts standalone with its own toolchain (NFR-PORT-0001, NFR-PORT-0002).
- Secrets (Basic credentials, DB password) only via env; never in tracked files or logs.
- Basic credential env vars (naming standard: `inbound_` = credential this service accepts, `outbound_` = credential this service sends):

| Project | Inbound (checks `Authorization` header against) | Outbound (sends in `Authorization` header) |
|---|---|---|
| web zones | - | `outbound_basic_auth_user`, `outbound_basic_auth_secret` (to bff) |
| bff | `inbound_basic_auth_user`, `inbound_basic_auth_secret` (web server credential) | `outbound_basic_auth_user`, `outbound_basic_auth_secret` (to backend) |
| backend | `inbound_basic_auth_user`, `inbound_basic_auth_secret` (bff credential) | - |

- Pairing: web `outbound_*` = bff `inbound_*`; bff `outbound_*` = backend `inbound_*`. bff refuses to start if its inbound and outbound credentials are equal (NFR-SEC-0007).

## Testing

- Levels: unit, integration (real Postgres/Temporal; other layers stubbed per contract), e2e (web only, real browser, full stack); all in-repo. Performance tests: none.
- Coverage: branch >= 90% per project, unit + integration together. Rules: `docs/REQUIREMENTS/foundation/shared-quality.md`.
- Frameworks: TypeScript projects use Vitest (V8 coverage), React Testing Library and MSW for contract stubs; backend uses JUnit 5, AssertJ, Mockito, Testcontainers (PostgreSQL), Temporal TestWorkflowEnvironment and JaCoCo; E2E uses Playwright. Test entry point: one full-check command per project, not yet created.
- Size limits: counted lines and sized functions as defined in `docs/REQUIREMENTS/GLOSSARY.md`; ESLint for TypeScript, Checkstyle and PMD NcssCount for Java.
- Backend generated code: build output only (`build/generated/openapi/` or `target/generated-sources/openapi/`), not committed.

## Styling

- Visual source: Figma Make file (`gain.json` `ux_project`), not a Figma Design file. Figma MCP addresses it by make file key `bqtEwMpfJiHRjcfHPZCC6F`; Make files expose different MCP tooling than Design files, verify design-to-code support before UI work.
- CSS approach and design tokens: undecided (A19 remainder).

## SDLC

- SCM: GitHub, `gain.json` `scm_project`. Issues: GitHub Issues, `gain.json` `issue_tracker_project`. Wiki, test management, monitoring, logging: none.
- CI: none for now (A23).
- AI tooling: Claude Code only, Rosetta plugin 3.1.21. Code navigation: `docs/CODEMAP.md` only (no LSP, no code graph).

## How-tos

- Existing commands. Build / run / test: none exist yet. Add per service when scaffolded.
- Regenerate code map: `bash agents/TEMP/gen-codemap.sh` (script is git-ignored, A27).
