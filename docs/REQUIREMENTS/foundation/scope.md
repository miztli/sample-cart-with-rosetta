# foundation/scope.md: Foundation goal, scope, actors, ISO 25010 sweep

> Area: FND (project foundation for web, bff, backend). Target state only.

## Goal

- G1: Every layer (web, bff, backend) starts from one enforced quality baseline: tested, contract-defined, consistently structured, secured between layers, and resilient to slow or failing dependencies.

## Sub-goals

- G1.1 Quality gates: unit and integration tests, branch coverage, formatting, lint, type checks, complexity limits fail the build when violated; the web layer has an E2E harness with a smoke test per zone.
- G1.2 Contracts: bff and backend APIs are defined contract-first in OpenAPI and reviewed by a human before implementation.
- G1.3 Errors: one error response format and one error code catalog across bff and backend.
- G1.4 Security between layers: every call web server -> bff and bff -> backend carries the caller's own HTTP Basic credential; each layer accepts only its expected caller.
- G1.5 Resilience: every REST integration has a timeout and a circuit breaker.
- G1.8 Portability: the full stack runs with Docker Compose alone, and each project can be started standalone with its own toolchain.
- G1.6 Structure: each layer has a defined package/folder structure with enforced dependency direction.
- G1.7 Traceability at runtime: one correlation ID follows each request through all layers, logs and error responses.

## In scope

- Layers: web (zones shell, catalog, checkout), bff, backend.
- E2E test harness and smoke test for the web layer.
- Local runtime with Docker Compose, and standalone start of each project.

## Out of scope

- Shop features (pages, cart, order behavior): covered by feature requirements.
- E2E tests of page flows: covered by feature requirements.
- Shopper authentication: shoppers are anonymous guests.
- Public-edge protections (cookie flags, cart id unguessability, origin checks, rate limiting): excluded by user 2026-11-28.
- CI pipeline, performance tests, monitoring.

## Actors

- Shopper browser: calls the web server only.
- Web server: Next.js server side of each zone; Basic-auth caller of the bff.
- bff: accepts the web server credential; Basic-auth caller of the backend.
- Backend: accepts the bff credential.
- Developer: runs builds and tests; reviews contracts.

## ISO 25010 sweep

| Bucket | Decision | Where |
|---|---|---|
| MAIN | In scope | shared-quality.md, web.md, bff.md, backend.md |
| DATA (not ISO) | Table ownership | backend.md |
| SEC | In scope (service-to-service only) | shared-security.md, web.md |
| REL | In scope (correlation, timeouts, circuit breakers) | shared-api.md, shared-resilience.md, web.md, bff.md |
| COMP | In scope via OpenAPI contracts | shared-api.md |
| PERF | Out of scope: no performance tests in v1 (gain.json). Timeouts are reliability limits, not performance targets. Confirmed by miztli melgoza 2026-11-28 | - |
| USE | Out of scope: foundation has no shopper-facing behavior beyond FR-WEB-0100. Confirmed by miztli melgoza 2026-11-28 | - |
| PORT | In scope: Docker Compose runtime and standalone start per project | shared-quality.md |
| FUNC | Out of scope: no business functions in foundation. Confirmed by miztli melgoza 2026-11-28 | - |
| SAFE | Out of scope: no physical or human-safety impact. Confirmed by miztli melgoza 2026-11-28 | - |
