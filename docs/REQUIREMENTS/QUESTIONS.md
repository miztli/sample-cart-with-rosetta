# QUESTIONS.md: Open questions and assumptions for requirements

> IDs `Q-<AREA>-#`. On resolution: move the answer into the requirement, mark the row RESOLVED with date.

| ID | Question | Current assumption | Affects |
|---|---|---|---|
| Q-FND-1 | Are web and bff written in TypeScript? | RESOLVED 2026-11-28: yes | NFR-MAIN-0007 |
| Q-FND-2 | Do unit and integration tests count together toward 90% branch coverage? | RESOLVED 2026-11-28: yes | NFR-MAIN-0001 |
| Q-FND-3 | Access token lifetime and early renewal | OBSOLETE 2026-11-28: OAuth2 replaced by Basic auth | NFR-SEC-0006, NFR-SEC-0004 (Removed) |
| Q-FND-4 | Circuit breaker thresholds; authorization-server call timeout | RESOLVED 2026-11-28: 50% of last 20 calls, min 10; open 30 s; 3 trial calls, close if fewer than 2 fail; 3 s auth-server timeout obsolete | NFR-REL-0003, NFR-REL-0005, NFR-REL-0006 |
| Q-FND-5 | Folder and package structures for web, bff, backend | RESOLVED 2026-11-28: as written | NFR-MAIN-0100, NFR-MAIN-0200, NFR-MAIN-0300 |
| Q-FND-6 | Out-of-scope decisions for ISO 25010 buckets PERF, USE, PORT, FUNC, SAFE | RESOLVED 2026-11-28: PERF, USE, FUNC, SAFE out of scope; PORT in scope: Docker Compose only (NFR-PORT-0001) | foundation/scope.md, foundation/shared-quality.md |
| Q-FND-7 | Which authorization server product | OBSOLETE 2026-11-28: no authorization server | NFR-SEC-0001 (Removed) |
| Q-FND-8 | Correlation ID was Should; error body always contains it. Raise to Must? | RESOLVED 2026-11-28: Must | NFR-REL-0001, INT-ERR-0001 |
| Q-FND-9 | AI-added rules: limits apply to test code; bff/backend not exposed outside runtime | Test code: RESOLVED 2026-11-28: excluded. Network isolation: RESOLVED 2026-11-28: keep (Should) | NFR-MAIN-0005, NFR-SEC-0102 |

## Risks

| ID | Risk | Mitigation |
|---|---|---|
| R-FND-1 | (Obsolete: no authorization server) | - |
| R-FND-4 | Basic credentials travel unencrypted over plain HTTP inside the local runtime network | Accepted by user 2026-11-28 for local runtime; revisit with TLS before any shared or hosted environment |
| R-FND-2 | 90% branch coverage on UI zones can push low-value tests | Generated code excluded; review test value in PRs |
| R-FND-3 | Breaker thresholds tuned for production may never trip in local demos | Tests drive breaker states with stubs |
