# CHANGES.md: Requirements change log

- 2026-11-28: Added foundation requirements: shared quality, API, security, resilience; web, bff, backend; glossary, questions, traceability. Approved by miztli melgoza.
- 2026-11-28: Service auth switched from OAuth2 client credentials to HTTP Basic (one credential per caller). Removed NFR-SEC-0001, 0003, 0004, 0006; added NFR-SEC-0007; reworded NFR-SEC-0002, 0005, 0101, INT-ERR-0004, NFR-REL-0003, 0006, 0101, 0200, NFR-MAIN-0003, 0100, 0101, 0200. Re-approved.
- 2026-11-28: Added NFR-PORT-0001 (Docker Compose runtime) and NFR-PORT-0002 (standalone start per project). Approved.
- 2026-11-28: NFR-REL-0001 names the correlation header `X-Correlation-Id` (user decision).
- 2026-11-29: Defined size-limit counting terms in GLOSSARY (Counted line, Sized function, Size-limited file); NFR-MAIN-0005 notes name the lint rules; NFR-MAIN-0300 notes set the backend generated-code folder to build output (Gradle: build/generated/openapi/). backend.md header no longer refers to OAuth. User decisions.
