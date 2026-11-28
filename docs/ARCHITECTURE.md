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
| web | Next.js Multi-Zones | `web/shell`: layout, header, cart badge; `web/catalog`: Home, Product details; `web/checkout`: Cart, Order details. Pages: `docs/CONTEXT.md#pages`. Talks only to bff | - |
| bff | Node.js | REST/JSON API for the UI; aggregates backend calls per page | - |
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
- Shopper identity: guest only, no auth in v1; cart id in a cookie, cart persisted in Postgres. Cookie issuer (web vs bff): tech specs.
- Backend modules interact through module APIs, not each other's tables (modular monolith rule).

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

- Rosetta layout: `docs/` (CONTEXT, ARCHITECTURE, ASSUMPTIONS, TODO, TECHSTACK, DEPENDENCIES, CODEMAP), `agents/` (IMPLEMENTATION, MEMORY, init state), `plans/<FEATURE>/` (specs + plans, not yet created), `agents/TEMP/` (scratch, git-ignored).

## Configuration

- Per-environment config via env vars; `.env*` git-ignored, `.env.example` allowed (`.gitignore`).
- Environments: local only for now (`gain.json` hosting = Local, Docker Compose).

## Testing

- Levels: unit, integration, e2e; all in-repo (`gain.json`). Performance tests: none.
- Frameworks per layer: undecided (A25). Test entry point: none yet.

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
