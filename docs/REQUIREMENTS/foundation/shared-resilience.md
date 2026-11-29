# foundation/shared-resilience.md: Timeouts and circuit breakers for REST integrations

> Area: FND. REST integrations: web server -> bff, bff -> backend. Per-hop timeout values: NFR-REL-0100, NFR-REL-0101, NFR-REL-0200. Terms: ../GLOSSARY.md.

## NFR-REL-0006: Every REST integration is time-bounded

```xml
<req id="NFR-REL-0006" type="NFR" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>Configured timeout on every REST integration</title>
  <statement>Every REST integration shall have a configured timeout; none is unbounded.</statement>
  <rationale>An unbounded call can hold a request forever.</rationale>
  <acceptance>
    <criteria id="NFR-REL-0006.AC1" ears="unwanted" if="an outbound REST client is created without a timeout" system="the project build" shall="fail a test that checks every outbound client"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-REL-0002: Timeout ordering

```xml
<req id="NFR-REL-0002" type="NFR" level="System" ticketId="" classification="technical"
     source="Inferred" priority="Must" verification="Analysis"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>Outer hop timeouts exceed inner hop timeouts</title>
  <statement>For every chain of hops, the timeout of a hop shall exceed the timeout of the next inner hop by at least 2 seconds. This applies to the browser -> web server -> bff -> backend chain and to any hop added later.</statement>
  <rationale>When the inner hop times out first, the outer hop still has time to receive and translate the error, so the shopper gets a defined error instead of a dropped connection. 2 s margin derived from the user-set values 14/12/10 s.</rationale>
  <acceptance>
    <criteria id="NFR-REL-0002.AC1" ears="ubiquitous" system="the values of NFR-REL-0100, NFR-REL-0101 and NFR-REL-0200" shall="decrease by at least 2 s per inner hop"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-REL-0003: Circuit breaker opening

```xml
<req id="NFR-REL-0003" type="NFR" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="NFR-REL-0006"
     implementation="NotStarted">
  <title>Circuit breaker per REST integration opens on failure rate</title>
  <statement>Each REST integration shall pass through its own circuit breaker. A failure is a timeout, a connection error, or a 5xx response; 4xx responses are not failures. The breaker opens when at least 50% of the last 20 calls failed, evaluated only after at least 10 calls.</statement>
  <rationale>Pattern required by user for every REST integration. One breaker per integration so one failing target does not affect calls to another.</rationale>
  <acceptance>
    <criteria id="NFR-REL-0003.AC1" ears="event" when="10 of the last 20 bff -> backend calls timed out" system="the bff" shall="open the backend circuit breaker"/>
    <criteria id="NFR-REL-0003.AC2" ears="state" while="9 of the last 20 calls failed" system="the caller" shall="keep the breaker closed"/>
    <criteria id="NFR-REL-0003.AC3" ears="state" while="fewer than 10 calls were made and all failed" system="the caller" shall="keep the breaker closed"/>
    <criteria id="NFR-REL-0003.AC4" ears="event" when="20 consecutive calls return 404" system="the caller" shall="keep the breaker closed"/>
    <criteria id="NFR-REL-0003.AC5" ears="event" when="10 of the last 20 web server -> bff calls failed" system="the web server" shall="open the bff circuit breaker"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-REL-0004: Open circuit fails fast

```xml
<req id="NFR-REL-0004" type="NFR" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="NFR-REL-0003, INT-ERR-0002"
     implementation="NotStarted">
  <title>Calls through an open breaker fail immediately</title>
  <statement>While a breaker is open, every call through it shall fail within 100 milliseconds with UPSTREAM_UNAVAILABLE, without contacting the target.</statement>
  <rationale>Failing fast protects the caller and gives the target time to recover. 100 ms makes "immediately" measurable.</rationale>
  <acceptance>
    <criteria id="NFR-REL-0004.AC1" ears="state" while="the backend breaker is open" system="the bff" shall="answer each request needing the backend with 503 UPSTREAM_UNAVAILABLE within 100 ms and make no backend call"/>
    <criteria id="NFR-REL-0004.AC2" ears="state" while="the bff breaker is open" system="the web server" shall="show the generic error of FR-WEB-0100 without calling the bff"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-REL-0005: Circuit breaker recovery

```xml
<req id="NFR-REL-0005" type="NFR" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="NFR-REL-0004"
     implementation="NotStarted">
  <title>Breaker tests recovery after 30 seconds</title>
  <statement>After 30 seconds open, a breaker shall allow 3 trial calls. It closes when fewer than 2 of the 3 fail, and opens again for another 30 seconds otherwise.</statement>
  <rationale>Trial calls detect recovery without flooding a target that is still down.</rationale>
  <acceptance>
    <criteria id="NFR-REL-0005.AC1" ears="event" when="the breaker has been open for 30 s and 1 of 3 trial calls fails" system="the caller" shall="close the breaker"/>
    <criteria id="NFR-REL-0005.AC2" ears="event" when="2 of 3 trial calls fail" system="the caller" shall="open the breaker for another 30 s"/>
    <criteria id="NFR-REL-0005.AC3" ears="state" while="the breaker has been open for 29 s" system="the caller" shall="make no trial call"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes>No automatic retries are required.</notes>
</req>
```
