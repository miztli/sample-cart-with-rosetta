# foundation/web.md: Web layer foundation (zones shell, catalog, checkout)

> Area: WEB. Shared rules also apply: shared-quality.md, shared-api.md (as consumer), shared-security.md (as client), shared-resilience.md. Terms: ../GLOSSARY.md.

## NFR-MAIN-0100: Zone folder structure

```xml
<req id="NFR-MAIN-0100" type="NFR" level="Subsystem" subsystem="web" ticketId="" classification="technical"
     source="Inferred" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>Folder structure of each zone</title>
  <statement>Each zone (web/shell, web/catalog, web/checkout) shall use this structure:
    src/app/ routes, layouts and pages only, with no business logic;
    src/features/&lt;feature&gt;/ components, server actions and view logic of one feature;
    src/shared/ui/ reusable presentational components with no data fetching;
    src/server/bff/ hand-written wrapper of the bff client (credential, timeout, circuit breaker, correlation ID);
    src/server/config/ environment configuration;
    src/generated/ generated-code folder (bff client generated from the bff contract);
    tests/integration/ integration tests.
  Unit tests sit next to the file they test. Dependency direction: app -> features -> shared and server; shared and server never import features or app.</statement>
  <rationale>User asked for a defined package structure. Same layout in all three zones lets a developer or AI agent move between zones without relearning; thin routes keep logic unit-testable; a separate generated folder makes coverage and lint exclusion testable.</rationale>
  <acceptance>
    <criteria id="NFR-MAIN-0100.AC1" ears="unwanted" if="a file under src/shared or src/server imports from src/features or src/app" system="the zone build" shall="fail with a lint violation"/>
    <criteria id="NFR-MAIN-0100.AC2" ears="unwanted" if="a file under src/app contains a function other than a route, layout or page component" system="the zone build" shall="fail with a lint violation"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-MAIN-0101: E2E harness and smoke test

```xml
<req id="NFR-MAIN-0101" type="NFR" level="Subsystem" subsystem="web" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>E2E test harness with zone smoke test</title>
  <statement>The web layer shall have an E2E test suite in web/e2e/ that drives a real browser against the full running stack (all zones, bff, backend and their infrastructure) with no stubs, run by one documented command. The foundation suite contains one smoke test per zone that opens that zone's placeholder route through the shell URL and passes when the response is HTTP 200 and the browser console shows no error. Page-flow E2E tests are defined by feature requirements.</statement>
  <rationale>E2E is the only level proving all layers work together, including routing between zones. Page flows are deferred to feature requirements by user decision; placeholder routes give the harness something to test before features exist.</rationale>
  <acceptance>
    <criteria id="NFR-MAIN-0101.AC1" ears="event" when="the E2E command runs against the started stack" system="the E2E suite" shall="open one placeholder route of each of shell, catalog and checkout through the shell URL and pass"/>
    <criteria id="NFR-MAIN-0101.AC2" ears="unwanted" if="the catalog zone is stopped" system="the catalog smoke test" shall="fail"/>
    <criteria id="NFR-MAIN-0101.AC3" ears="unwanted" if="a smoke test fails" system="the E2E suite" shall="save a screenshot and the browser console log of the failure"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes>Placeholder routes are replaced by real pages in feature work.</notes>
</req>
```

## NFR-SEC-0100: Browser talks only to its own web server

```xml
<req id="NFR-SEC-0100" type="NFR" level="Subsystem" subsystem="web" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>Only the web server calls the bff</title>
  <statement>Browser-side code shall send requests only to the web server of its own origin. Only the web server shall call the bff.</statement>
  <rationale>User decision: the browser never calls the bff, so the bff only ever sees calls carrying the web server credential.</rationale>
  <acceptance>
    <criteria id="NFR-SEC-0100.AC1" ears="event" when="each zone's placeholder route is loaded and used in the browser" system="the browser network log" shall="show requests only to the web server origin"/>
    <criteria id="NFR-SEC-0100.AC2" ears="unwanted" if="a client-side component imports a module under src/server" system="the zone build" shall="fail"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-SEC-0101: No credentials in the browser

```xml
<req id="NFR-SEC-0101" type="NFR" level="Subsystem" subsystem="web" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="NFR-SEC-0007"
     implementation="NotStarted">
  <title>Caller credentials never reach the browser</title>
  <statement>No Basic credential, Authorization header value, or bff address shall be sent to the browser in HTML, JavaScript bundles, or responses.</statement>
  <rationale>A credential only protects a hop when it stays on a server; a credential in the browser can be copied and replayed.</rationale>
  <acceptance>
    <criteria id="NFR-SEC-0101.AC1" ears="ubiquitous" system="the built browser bundles of each zone" shall="contain no Basic credential or bff address"/>
    <criteria id="NFR-SEC-0101.AC2" ears="event" when="a placeholder route is rendered" system="the HTML response" shall="contain no Basic credential or Authorization header value"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-SEC-0102: bff not exposed outside the runtime

```xml
<req id="NFR-SEC-0102" type="NFR" level="System" ticketId="" classification="technical"
     source="Inferred" priority="Should" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>bff and backend reachable only inside the local runtime network</title>
  <statement>In the local runtime, the bff and the backend shall accept connections only from inside the runtime network; only the web server port is published to the host. Integration test setups are excluded.</statement>
  <rationale>Defense in depth: even with credential checks, unreachable services cannot be probed from outside.</rationale>
  <acceptance>
    <criteria id="NFR-SEC-0102.AC1" ears="event" when="a request is sent from the host machine to the bff port of the started runtime" system="the local runtime" shall="refuse the connection"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-REL-0100: Browser to web server timeout

```xml
<req id="NFR-REL-0100" type="NFR" level="Subsystem" subsystem="web" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="NFR-REL-0002, FR-WEB-0100"
     implementation="NotStarted">
  <title>14-second limit on browser calls to the web server</title>
  <statement>Browser-side calls to the web server (server actions and route handlers) shall be abandoned after 14 seconds, and the shopper shall see the generic error of FR-WEB-0100.</statement>
  <rationale>Value set by user.</rationale>
  <acceptance>
    <criteria id="NFR-REL-0100.AC1" ears="unwanted" if="the web server has not answered a browser call after 14 s" system="the browser-side code" shall="show the generic error without a correlation ID"/>
    <criteria id="NFR-REL-0100.AC2" ears="event" when="the web server answers after 13 s" system="the browser-side code" shall="use the answer"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-REL-0101: Web server to bff timeout

```xml
<req id="NFR-REL-0101" type="NFR" level="Subsystem" subsystem="web" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="NFR-REL-0002, NFR-REL-0003"
     implementation="NotStarted">
  <title>12-second limit on web server calls to the bff</title>
  <statement>Each web server call to the bff shall be abandoned after 12 seconds and counted as a circuit-breaker failure.</statement>
  <rationale>Value set by user.</rationale>
  <acceptance>
    <criteria id="NFR-REL-0101.AC1" ears="unwanted" if="the bff stub delays its answer by 12.5 s" system="the web server" shall="render the generic error of FR-WEB-0100 with the correlation ID"/>
    <criteria id="NFR-REL-0101.AC2" ears="event" when="the bff answers after 11 s" system="the web server" shall="use the answer"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## FR-WEB-0100: Generic error shown to the shopper

```xml
<req id="FR-WEB-0100" type="FR" level="Subsystem" subsystem="web" ticketId="" classification="business"
     source="Inferred" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="INT-ERR-0001"
     implementation="NotStarted">
  <title>Generic error message for unexpected failures</title>
  <statement>When a page or action fails because of a bff error, a timeout, or an open circuit breaker, and no feature requirement defines a message for that error code, the zone shall show the shopper a generic non-technical message, plus the correlation ID when one is known. The shell header and navigation stay rendered. Error codes and descriptions from the bff are not shown to the shopper.</statement>
  <rationale>Shoppers need a clear signal without technical noise; the correlation ID lets a developer find the logs.</rationale>
  <acceptance>
    <criteria id="FR-WEB-0100.AC1" ears="unwanted" if="the bff returns 500 INTERNAL_ERROR for a page load" system="the zone" shall="render the generic message with the correlation ID and the shell header and navigation"/>
    <criteria id="FR-WEB-0100.AC2" ears="unwanted" if="an action fails with 503 UPSTREAM_UNAVAILABLE" system="the zone" shall="show the generic message without the error code or description text"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes>Message wording comes from the Figma design or feature requirements.</notes>
</req>
```
