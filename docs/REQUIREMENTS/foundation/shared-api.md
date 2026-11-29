# foundation/shared-api.md: OpenAPI contracts, error format, correlation

> Area: FND. Applies to bff and backend HTTP APIs and to their consumers (web server, bff). Terms: ../GLOSSARY.md.

## INT-API-0001: Contract-first OpenAPI

```xml
<req id="INT-API-0001" type="INT" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>OpenAPI contract is the source of truth for bff and backend</title>
  <statement>The bff API and the backend API shall each be defined by one OpenAPI 3.1 contract file committed in that project. Server interfaces and request/response types are generated from the contract. Every exposed HTTP operation, including health operations, shall be declared in the contract with at least one 2xx response and the error responses it can return, using the INT-ERR-0001 body.</statement>
  <rationale>Generating from the contract keeps code and documentation identical and makes the contract reviewable before code exists.</rationale>
  <acceptance>
    <criteria id="INT-API-0001.AC1" ears="ubiquitous" system="bff and backend" shall="each contain exactly one contract file that passes OpenAPI 3.1 schema validation"/>
    <criteria id="INT-API-0001.AC2" ears="unwanted" if="an HTTP operation is exposed that is not in the contract" system="the project build" shall="fail"/>
    <criteria id="INT-API-0001.AC3" ears="unwanted" if="a contract operation declares no 4xx or 5xx response" system="the project build" shall="fail"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## INT-API-0004: Contract review before implementation

```xml
<req id="INT-API-0004" type="INT" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Inspection"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="INT-API-0001"
     implementation="NotStarted">
  <title>Human approves contract changes before implementation</title>
  <statement>A change to the bff or backend contract shall be approved by a human reviewer before any implementation of that change is merged. The approved contract change is merged first or in the same reviewed change as its implementation, never after it.</statement>
  <rationale>Human review of the API shape is cheapest before code exists; this is the purpose of contract-first set by the user.</rationale>
  <acceptance>
    <criteria id="INT-API-0004.AC1" ears="ubiquitous" system="the repository history" shall="show for every merged API change an approving human review that includes the contract diff"/>
    <criteria id="INT-API-0004.AC2" ears="unwanted" if="an implementation merge changes API behavior without a matching approved contract change" system="the reviewer" shall="record the merge as non-compliant and open a fix"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes>Process requirement; verified by inspecting pull requests.</notes>
</req>
```

## INT-API-0002: Generated consumer clients

```xml
<req id="INT-API-0002" type="INT" level="System" ticketId="" classification="technical"
     source="Inferred" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="INT-API-0001"
     implementation="NotStarted">
  <title>Consumers call APIs through clients generated from the contract</title>
  <statement>The web server shall call the bff only through a client generated from the bff contract, and the bff shall call the backend only through a client generated from the backend contract. Hand-written HTTP calls to these APIs are not allowed.</statement>
  <rationale>A generated client turns a contract change into a build error in the consumer instead of a runtime failure.</rationale>
  <acceptance>
    <criteria id="INT-API-0002.AC1" ears="event" when="a contract field used by a consumer is renamed and the client is regenerated" system="the consumer build" shall="fail with a type error"/>
    <criteria id="INT-API-0002.AC2" ears="unwanted" if="hand-written code outside the client wrapper calls the bff or backend URL" system="the consumer build" shall="fail with a lint violation"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## INT-API-0003: Contract conformance tests

```xml
<req id="INT-API-0003" type="INT" level="System" ticketId="" classification="technical"
     source="Inferred" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="INT-API-0001, NFR-MAIN-0003"
     implementation="NotStarted">
  <title>Implementation conforms to its contract</title>
  <statement>Integration tests of bff and backend shall validate every response of the project under test against the project's contract, for success and error responses, and fail on any mismatch.</statement>
  <rationale>Generation covers types; runtime validation catches drift in status codes, required fields, and formats.</rationale>
  <acceptance>
    <criteria id="INT-API-0003.AC1" ears="unwanted" if="an endpoint returns a field not declared in its response schema" system="the integration test" shall="fail"/>
    <criteria id="INT-API-0003.AC2" ears="unwanted" if="an endpoint returns a status code not declared for that operation" system="the integration test" shall="fail"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## INT-ERR-0001: Error response body

```xml
<req id="INT-ERR-0001" type="INT" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="NFR-REL-0001"
     implementation="NotStarted">
  <title>Common error response body</title>
  <statement>Every 4xx and 5xx response of bff and backend shall have a JSON body with exactly two fields: `correlationId` (string, the request's correlation ID) and `errors` (array of one or more objects, each with `code` (string, from INT-ERR-0002 or a feature-defined code) and `description` (string, human-readable, English)). A request with several validation problems returns one `errors` entry per problem.</statement>
  <rationale>One shape lets every consumer handle errors with one code path. Kept minimal by user decision instead of RFC 9457.</rationale>
  <acceptance>
    <criteria id="INT-ERR-0001.AC1" ears="event" when="bff or backend returns any 4xx or 5xx response" system="the receiving layer" shall="return a body with a non-empty correlationId and at least one errors entry, and no other top-level field"/>
    <criteria id="INT-ERR-0001.AC2" ears="event" when="a request has 2 invalid fields" system="the receiving layer" shall="return 2 errors entries, each with code VALIDATION_FAILED"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes>Example: {"correlationId":"3f2a...","errors":[{"code":"VALIDATION_FAILED","description":"quantity must be at least 1"}]}</notes>
</req>
```

## INT-ERR-0002: Error code catalog

```xml
<req id="INT-ERR-0002" type="INT" level="System" ticketId="" classification="technical"
     source="Inferred" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="INT-ERR-0001"
     implementation="NotStarted">
  <title>Foundation error codes and HTTP statuses</title>
  <statement>bff and backend shall use these codes and statuses: VALIDATION_FAILED 400 (including malformed JSON); UNAUTHENTICATED 401; FORBIDDEN 403; NOT_FOUND 404 (unknown resource or route); METHOD_NOT_ALLOWED 405; CONFLICT 409; UNSUPPORTED_MEDIA_TYPE 415; INTERNAL_ERROR 500. Only the bff emits UPSTREAM_ERROR 502, UPSTREAM_UNAVAILABLE 503 and UPSTREAM_TIMEOUT 504. Feature requirements may add codes; each maps to one status listed here. Codes are upper snake case and never reused with a different meaning.</statement>
  <rationale>A fixed catalog gives consumers stable, machine-readable error meaning independent of description text. Upstream codes belong to the bff because only it calls another layer over REST.</rationale>
  <acceptance>
    <criteria id="INT-ERR-0002.AC1" ears="event" when="a request references an unknown resource id" system="the receiving layer" shall="return 404 with code NOT_FOUND"/>
    <criteria id="INT-ERR-0002.AC2" ears="unwanted" if="a request body is not valid JSON" system="the receiving layer" shall="return 400 with code VALIDATION_FAILED"/>
    <criteria id="INT-ERR-0002.AC3" ears="unwanted" if="an unhandled exception occurs while processing a request" system="the receiving layer" shall="return 500 with code INTERNAL_ERROR"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## INT-ERR-0003: No internal details in errors

```xml
<req id="INT-ERR-0003" type="INT" level="System" ticketId="" classification="technical"
     source="Inferred" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="INT-ERR-0001"
     implementation="NotStarted">
  <title>Error responses hide internal details</title>
  <statement>Error responses of bff and backend shall not contain stack traces, exception class names, SQL, file paths, host names, or secret values. The full details are written to the receiving layer's log with the same correlation ID.</statement>
  <rationale>Internal details help attackers and confuse consumers; the correlation ID links the response to the log entry.</rationale>
  <acceptance>
    <criteria id="INT-ERR-0003.AC1" ears="unwanted" if="the database is unreachable during a request" system="the backend" shall="return 500 INTERNAL_ERROR whose body contains no exception name or SQL text"/>
    <criteria id="INT-ERR-0003.AC2" ears="event" when="any 5xx response is returned" system="the receiving layer" shall="write one log entry with the same correlationId and the exception details"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## INT-ERR-0004: Request validation against the contract

```xml
<req id="INT-ERR-0004" type="INT" level="System" ticketId="" classification="technical"
     source="Inferred" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="INT-API-0001, INT-ERR-0002, NFR-SEC-0002"
     implementation="NotStarted">
  <title>Invalid requests rejected per contract</title>
  <statement>bff and backend shall validate each request (path, query, headers, body) against their contract after authentication, and reject an invalid request with 400 VALIDATION_FAILED before running business logic or any downstream call.</statement>
  <rationale>Boundary validation keeps business code free of defensive checks. Authentication first so unauthenticated callers learn nothing about the API shape.</rationale>
  <acceptance>
    <criteria id="INT-ERR-0004.AC1" ears="unwanted" if="an authenticated request body misses a required field" system="the receiving layer" shall="return 400 VALIDATION_FAILED naming the field in description"/>
    <criteria id="INT-ERR-0004.AC2" ears="unwanted" if="the bff receives an invalid authenticated request" system="the bff" shall="make zero calls to the backend for that request"/>
    <criteria id="INT-ERR-0004.AC3" ears="unwanted" if="a request is both invalid and without a credential" system="the receiving layer" shall="return 401 UNAUTHENTICATED"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-REL-0001: Correlation ID propagation

```xml
<req id="NFR-REL-0001" type="NFR" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>Correlation ID across layers</title>
  <statement>The correlation ID travels in the HTTP header `X-Correlation-Id`. The web server shall create a correlation ID for each incoming browser request and send it on every call to the bff; the bff shall send it on every call to the backend. bff and backend shall reuse a received correlation ID and create one when none is received. Every log entry and every error response shall include it.</statement>
  <rationale>One ID across three layers lets a developer trace a failure end to end.</rationale>
  <acceptance>
    <criteria id="NFR-REL-0001.AC1" ears="event" when="one browser request causes a bff call and a backend call" system="web server, bff and backend" shall="log the same correlation ID"/>
    <criteria id="NFR-REL-0001.AC2" ears="event" when="the bff receives a request without a correlation ID" system="the bff" shall="create one and use it in its log, its backend call, and its response"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```
