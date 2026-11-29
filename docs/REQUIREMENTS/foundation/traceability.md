# foundation/traceability.md: Source -> goal -> requirement -> verification

> Goals: scope.md. Tests: planned verification until test IDs exist; replace with test names (keyed by AC ID) when implemented.

## Sources

- S1: ../../../requirements/initial-requirements.md (tech stack, target architecture)
- S2: User request 2026-11-28 (foundation: tests, E2E, OpenAPI, errors, auth between layers, package structure, 90% coverage, coding standards)
- S3: User decisions 2026-11-28 (Basic auth with one credential per hop, replacing OAuth2 client credentials; Docker Compose and standalone start; server-only bff calls, branch coverage, error body shape, contract-first both APIs with human review, complexity limits, page-flow E2E deferred, correlation ID, circuit breaker, timeouts 14/12/10 s)
- S4: ../../ARCHITECTURE.md (modular monolith boundaries, configuration)

## Matrix

| Requirement | Source | Goal | Verification (planned) |
|---|---|---|---|
| NFR-MAIN-0001 | S2, S3 | G1.1 | Coverage gate at 89.9 / 90.0 % |
| NFR-MAIN-0002 | S2 | G1.1 | Unit suite with network disabled |
| NFR-MAIN-0003 | S2 | G1.1 | Integration suite per project |
| NFR-MAIN-0004 | Inferred (S2 readability) | G1.1 | Seeded formatting violation |
| NFR-MAIN-0008 | Inferred (S2 code quality) | G1.1 | Seeded lint violations and suppressions |
| NFR-MAIN-0005 | S2, S3 | G1.1 | Seeded complexity and size violations |
| NFR-MAIN-0006 | Inferred | G1.1 | Demo: full-check with one failing gate |
| NFR-MAIN-0007 | Inferred | G1.1 | Seeded type error and compiler warning |
| NFR-MAIN-0101 | S2, S3 | G1.1 | E2E smoke suite |
| NFR-PORT-0001 | S3 | G1.8 | Demo: clean-machine Compose start |
| NFR-PORT-0002 | S3 | G1.8 | Demo: standalone start per project |
| INT-API-0001 | S2, S3 | G1.2 | Contract validation; undeclared-endpoint build check |
| INT-API-0004 | S3 | G1.2 | Pull request inspection |
| INT-API-0002 | Inferred | G1.2 | Consumer build after contract rename |
| INT-API-0003 | Inferred | G1.2 | Response validation in integration tests |
| INT-ERR-0001 | S2, S3 | G1.3 | Integration tests on error responses |
| INT-ERR-0002 | Inferred | G1.3 | Integration tests per status code |
| INT-ERR-0003 | Inferred | G1.3 | Integration test with database down |
| INT-ERR-0004 | Inferred | G1.3 | Integration tests with invalid requests |
| INT-ERR-0200 | Inferred | G1.3 | bff integration tests per backend failure |
| FR-WEB-0100 | Inferred | G1.3 | Web integration tests with bff error stubs |
| NFR-SEC-0007 | S2, S3 | G1.4 | Integration tests: each layer rejects the other caller's credential |
| NFR-SEC-0002 | S2, S3 | G1.4 | Integration tests with missing and wrong credentials |
| NFR-SEC-0005 | Inferred, S4 | G1.4 | Repository scan; log scan; startup test |
| NFR-SEC-0100 | S3 | G1.4 | E2E network log; build rule |
| NFR-SEC-0101 | S3 | G1.4 | Bundle and HTML scan |
| NFR-SEC-0102 | Inferred | G1.4 | Connection test from host |
| NFR-REL-0006 | S3 | G1.5 | Client timeout check test |
| NFR-REL-0002 | Inferred (S3 values) | G1.5 | Analysis of configured values |
| NFR-REL-0003 | S3 | G1.5 | Breaker tests with failing stubs |
| NFR-REL-0004 | S3 | G1.5 | Breaker open-state tests |
| NFR-REL-0005 | S3 | G1.5 | Breaker recovery tests |
| NFR-REL-0100 | S3 | G1.5 | Browser-side test with delayed server |
| NFR-REL-0101 | S3 | G1.5 | Web integration test with delayed bff stub |
| NFR-REL-0200 | S3 | G1.5 | bff integration test with delayed backend stub |
| NFR-MAIN-0100 | S2 | G1.6 | Lint dependency rules |
| NFR-MAIN-0200 | S2 | G1.6 | Lint dependency rules |
| NFR-MAIN-0300 | S2, S1 | G1.6 | Architecture tests |
| NFR-MAIN-0301 | S4 | G1.6 | Architecture tests |
| DATA-BE-0300 | S4 | G1.6 | Persistence code inspection |
| NFR-REL-0001 | S3 | G1.7 | Cross-layer log check |

## Goal coverage

- G1.1: NFR-MAIN-0001..0008, NFR-MAIN-0101
- G1.2: INT-API-0001..0004
- G1.3: INT-ERR-0001..0004, INT-ERR-0200, FR-WEB-0100
- G1.4: NFR-SEC-0002, NFR-SEC-0005, NFR-SEC-0007, NFR-SEC-0100..0102
- G1.5: NFR-REL-0002..0006, NFR-REL-0100, NFR-REL-0101, NFR-REL-0200
- G1.6: NFR-MAIN-0100, NFR-MAIN-0200, NFR-MAIN-0300, NFR-MAIN-0301, DATA-BE-0300
- G1.7: NFR-REL-0001
- G1.8: NFR-PORT-0001, NFR-PORT-0002

## Removed

- NFR-SEC-0001, NFR-SEC-0003, NFR-SEC-0004, NFR-SEC-0006: OAuth2 replaced by Basic auth (2026-11-28).
