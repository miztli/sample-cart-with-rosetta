# foundation/bff.md: bff layer foundation

> Area: BFF. Shared rules also apply: shared-quality.md, shared-api.md (as provider and consumer), shared-security.md (as resource server and client), shared-resilience.md. Terms: ../GLOSSARY.md.

## NFR-MAIN-0200: bff folder structure

```xml
<req id="NFR-MAIN-0200" type="NFR" level="Subsystem" subsystem="bff" ticketId="" classification="technical"
     source="Inferred" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="INT-API-0001, INT-API-0002"
     implementation="NotStarted">
  <title>Folder structure of the bff</title>
  <statement>The bff shall use this structure:
    contract/ the bff OpenAPI contract;
    src/generated/ generated-code folder (bff server types and backend client);
    src/features/&lt;resource&gt;/ route handler and service per API resource (for example catalog, cart, order);
    src/clients/backend/ hand-written wrapper of the generated backend client (credential, timeout, circuit breaker, correlation ID, error translation);
    src/shared/ errors, authentication, correlation, configuration;
    tests/integration/ integration tests.
  Unit tests sit next to the file they test. Dependency direction: features -> clients and shared; clients -> shared; shared and clients never import features.</statement>
  <rationale>User asked for a defined package structure. Grouping by resource keeps each page's aggregation in one place; isolating the backend client keeps resilience and security logic in one tested component.</rationale>
  <acceptance>
    <criteria id="NFR-MAIN-0200.AC1" ears="unwanted" if="a file under src/shared or src/clients imports from src/features" system="the bff build" shall="fail with a lint violation"/>
    <criteria id="NFR-MAIN-0200.AC2" ears="unwanted" if="a file under src/features imports the generated backend client directly" system="the bff build" shall="fail with a lint violation"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-REL-0200: bff to backend timeout

```xml
<req id="NFR-REL-0200" type="NFR" level="Subsystem" subsystem="bff" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="NFR-REL-0002, NFR-REL-0003, INT-ERR-0002"
     implementation="NotStarted">
  <title>10-second limit on bff calls to the backend</title>
  <statement>Each bff call to the backend shall be abandoned after 10 seconds, counted as a circuit-breaker failure, and answered to the web server with 504 UPSTREAM_TIMEOUT.</statement>
  <rationale>Value set by user; innermost hop has the shortest limit.</rationale>
  <acceptance>
    <criteria id="NFR-REL-0200.AC1" ears="unwanted" if="the backend stub delays its answer by 10.5 s" system="the bff" shall="return 504 UPSTREAM_TIMEOUT to the web server"/>
    <criteria id="NFR-REL-0200.AC2" ears="event" when="the backend answers after 9 s" system="the bff" shall="use the answer"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## INT-ERR-0200: Backend error translation

```xml
<req id="INT-ERR-0200" type="INT" level="Subsystem" subsystem="bff" ticketId="" classification="technical"
     source="Inferred" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="INT-ERR-0001, INT-ERR-0002, NFR-REL-0004"
     implementation="NotStarted">
  <title>bff translates backend failures into its own error responses</title>
  <statement>The bff shall answer the web server as follows when a backend call fails: backend 4xx other than 401 and 403 -> same status and same errors entries; backend 401 or 403 -> 500 INTERNAL_ERROR (a bff misconfiguration); any backend 5xx -> 502 UPSTREAM_ERROR; backend unreachable or breaker open -> 503 UPSTREAM_UNAVAILABLE; timeout -> NFR-REL-0200. The bff's own correlation ID is kept in every case.</statement>
  <rationale>4xx carry meaning for the shopper (e.g. out of stock) and pass through; upstream failures are labelled so the web layer can tell them from bff faults. A backend auth rejection is the bff's fault, not the web server's.</rationale>
  <acceptance>
    <criteria id="INT-ERR-0200.AC1" ears="event" when="the backend returns 409 CONFLICT" system="the bff" shall="return 409 with the same errors entries"/>
    <criteria id="INT-ERR-0200.AC2" ears="unwanted" if="the backend returns 503" system="the bff" shall="return 502 UPSTREAM_ERROR"/>
    <criteria id="INT-ERR-0200.AC3" ears="unwanted" if="the backend container is stopped" system="the bff" shall="return 503 UPSTREAM_UNAVAILABLE"/>
    <criteria id="INT-ERR-0200.AC4" ears="unwanted" if="the backend returns 401" system="the bff" shall="return 500 INTERNAL_ERROR and log the backend rejection"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```
