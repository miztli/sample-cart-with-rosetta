# ASSUMPTIONS

> Purpose: single register of unknowns, open decisions, and assumptions not settled by `requirements/initial-requirements.md` or `gain.json`.
> Content: one row per item: ID, unknown, proposal (NOT a decision), confidence in proposal, where the answer goes when resolved.
> Style: tables by priority, greppable IDs `A#`. Rules: never act on a proposal as fact; ask user; on resolution move the answer to the target file and mark the row `RESOLVED <date>: <answer>`.

## Legend

- Priority: HIGH = blocks specs/scaffolding or data model; MEDIUM = blocks a feature; LOW = later.
- Confidence: how likely the proposal matches user intent (H/M/L).
- RESOLVED rows: evidence = user decision 2026-11-28; the fact lives in "Resolves into" (one home; row is a pointer).

## HIGH

| ID | Unknown | Proposal | Conf | Resolves into |
|---|---|---|---|---|
| A1 | Total vs subtotal: tax, shipping, discounts? Where computed? | RESOLVED 2026-11-28 (user decision 2026-11-28): Total = Subtotal in v1; separate fields. Where computed: open, tech specs | - | CONTEXT#totals-and-money, ARCHITECTURE#layers |
| A2 | Shopper identity: guest vs sign-in; who owns a cart; cart persistence | RESOLVED 2026-11-28 (user decision 2026-11-28): guest only, no auth; cart id in cookie; cart in Postgres | - | CONTEXT#actors, ARCHITECTURE#boundaries |
| A3 | Payment on submit | RESOLVED 2026-11-28 (user decision 2026-11-28): mock payment step in Temporal saga; succeeds by default, config flag forces failure | - | CONTEXT#payment, ARCHITECTURE#order-submission-saga |
| A4 | Inventory / stock limits | RESOLVED 2026-11-28 (user decision 2026-11-28): stock tracked; add/increase blocked at stock 0; reserve at submit before payment; release on failure, commit on success | - | CONTEXT#stock, ARCHITECTURE#order-submission-saga |
| A5 | Product options (color, sizes): must shopper pick one? Is a cart item product+option? Add from Home with options? | RESOLVED 2026-11-28 (user decision 2026-11-28): cart item = variant (product+color+size); pick on Details; Home adds default variant | - | CONTEXT#cart, CONTEXT#pages |
| A6 | What Temporal.io orchestrates | RESOLVED 2026-11-28 (user decision 2026-11-28): order submission saga only | - | ARCHITECTURE#order-submission-saga |
| A7 | Micro frontend split and composition | RESOLVED 2026-11-28 (user decision 2026-11-28): Next.js Multi-Zones: shell + catalog + checkout | - | ARCHITECTURE#layers |
| A8 | API style web->bff and bff->backend | RESOLVED 2026-11-28 (user decision 2026-11-28): REST/JSON; backend contract-first OpenAPI | - | ARCHITECTURE#layers, TECHSTACK |
| A9 | Repo layout and final service names | RESOLVED 2026-11-28 (user decision 2026-11-28): flat `web/{shell,catalog,checkout}`, `bff/`, `backend/`; names confirmed; compose location still PROPOSAL | - | ARCHITECTURE#workspace-structure, gain.json servicesDescription |
| A10 | Backend: one Spring Boot service or several (catalog/cart/order) | RESOLVED 2026-11-28 (user decision 2026-11-28): one modular monolith; modules catalog, cart, order, payment-mock + Temporal worker | - | ARCHITECTURE#layers |

## MEDIUM

| ID | Unknown | Proposal | Conf | Resolves into |
|---|---|---|---|---|
| A11 | Currency, locale, price precision | RESOLVED 2026-11-28 (user decision 2026-11-28): USD only; decimal(10,2) | - | CONTEXT#totals-and-money |
| A12 | Catalog source and seeding; catalog size | Fixed seed data loaded on DB init; no admin UI | M | ARCHITECTURE#layers |
| A13 | Product images: source and hosting | Static placeholder images served locally | L | ARCHITECTURE |
| A14 | Ranking: scale, source, can shoppers rate? | Read-only 0-5 average from seed data | M | CONTEXT#glossary |
| A15 | Cart quantity: decrease allowed? min/max per item? | RESOLVED 2026-11-28 (user decision 2026-11-28): + and -, min 1; remove icon deletes item. Max: see A30 | - | CONTEXT#cart |
| A16 | After submit: navigate to Order details? Order history / lookup? Cart cleared? | Redirect to Order details; no history page in v1. (Cart cleared: settled by A6 saga step 4) | M | CONTEXT#user-flows |
| A17 | Order number format | Human-readable unique id | M | CONTEXT#glossary |
| A18 | Versions: Next.js, Node.js, Spring Boot, Temporal, PostgreSQL | RESOLVED 2026-11-28 (user decision 2026-11-28): latest stable/LTS at scaffold, pinned exact; Java 21 fixed | - | TECHSTACK#version-policy |
| A19 | Figma file URL; styling approach and design tokens | RESOLVED 2026-11-28 (user decision 2026-11-28): URL = Figma Make file. Still open: CSS approach, tokens (proposal: take from Figma) | M | gain.json ux_project, ARCHITECTURE#styling |
| A20 | Home: category filter, search, sorting, pagination? | None in v1 (not in requirements) | M | CONTEXT#pages |
| A21 | Cart price: price at add time vs live price at submit | Live price; order stores price snapshot at submit | L | CONTEXT#business-rules |
| A30 | Submit failure UX (stock unavailable / payment failed); can quantity exceed available stock before submit? | Stay on Cart with error message; cap + at available stock | M | CONTEXT#stock, CONTEXT#user-flows |

## LOW

| ID | Unknown | Proposal | Conf | Resolves into |
|---|---|---|---|---|
| A22 | Monitoring / logging | None; container logs only | H | gain.json, ARCHITECTURE |
| A23 | CI pipeline | None now; GitHub Actions later | M | gain.json build_management |
| A24 | Which parts run in Docker Compose | RESOLVED 2026-11-28 (user decision 2026-11-28): all services + Postgres + Temporal; each project also startable standalone | - | ARCHITECTURE#configuration, REQUIREMENTS NFR-PORT-0001..0002 |
| A25 | Test frameworks per layer | RESOLVED 2026-11-29 (user decision 2026-11-29): Vitest (TypeScript), JUnit 5 (Java), Playwright (E2E) | - | ARCHITECTURE#testing, TECHSTACK.md |
| A26 | Cart lifetime / expiry | No expiry in v1 | M | CONTEXT#business-rules |
| A27 | CODEMAP generator `agents/TEMP/gen-codemap.sh` is git-ignored and hard-codes an absolute path | Move to a tracked scripts dir, use relative root | M | ARCHITECTURE#how-tos |
| A28 | Responsive / accessibility targets | Follow Figma; basic a11y | L | ARCHITECTURE#styling |
| A29 | GitHub repo URL and Issues URL | RESOLVED 2026-11-28 (user decision 2026-11-28): github.com/miztli/sample-cart-with-rosetta (+ /issues) | - | gain.json scm_project, issue_tracker_project |
