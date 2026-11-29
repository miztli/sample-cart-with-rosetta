# foundation/shared-security.md: Service-to-service authentication and authorization

> Area: FND. HTTP Basic authentication between web server -> bff and bff -> backend. Shoppers are anonymous; no shopper authentication. Terms: ../GLOSSARY.md.

## NFR-SEC-0007: One credential per caller

```xml
<req id="NFR-SEC-0007" type="NFR" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="NFR-SEC-0005"
     implementation="NotStarted">
  <title>Each caller has its own Basic credential, accepted only by the next layer</title>
  <statement>The web server and the bff shall each have their own Basic credential (username and password), and shall send it on every call to the next layer. The bff shall accept only the web server credential; the backend shall accept only the bff credential. The two credentials shall differ. Accepting exactly one known caller is the complete authorization model between layers; no per-operation permissions exist.</statement>
  <rationale>Basic auth chosen by user to avoid an authorization server. One credential per hop keeps the call chain web -> bff -> backend unskippable: the web server credential does not open the backend.</rationale>
  <acceptance>
    <criteria id="NFR-SEC-0007.AC1" ears="event" when="the web server calls the bff" system="the web server" shall="send the web server Basic credential"/>
    <criteria id="NFR-SEC-0007.AC2" ears="unwanted" if="the backend receives the web server credential" system="the backend" shall="return 401 UNAUTHENTICATED"/>
    <criteria id="NFR-SEC-0007.AC3" ears="unwanted" if="both credentials are configured with the same username and password" system="the bff" shall="refuse to start and name the conflicting settings"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-SEC-0002: Credential validation

```xml
<req id="NFR-SEC-0002" type="NFR" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="NFR-SEC-0007, INT-ERR-0002"
     implementation="NotStarted">
  <title>bff and backend accept only their expected caller's credential</title>
  <statement>bff and backend shall reject with 401 UNAUTHENTICATED every request to a non-public operation that has no Basic credential, a malformed one, or one that does not match the expected caller's credential (NFR-SEC-0007). Only health operations are public.</statement>
  <rationale>Every inbound call must prove it comes from the expected service.</rationale>
  <acceptance>
    <criteria id="NFR-SEC-0002.AC1" ears="unwanted" if="a request has no Authorization header" system="bff and backend" shall="return 401 UNAUTHENTICATED"/>
    <criteria id="NFR-SEC-0002.AC2" ears="unwanted" if="a request carries the right username with a wrong password" system="the receiving layer" shall="return 401 UNAUTHENTICATED"/>
    <criteria id="NFR-SEC-0002.AC3" ears="event" when="a request carries the expected caller's credential" system="the receiving layer" shall="process the request"/>
    <criteria id="NFR-SEC-0002.AC4" ears="event" when="a health operation is called without a credential" system="the receiving layer" shall="answer with 2xx"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes>Credentials travel over plain HTTP inside the local runtime network; accepted risk R-FND-4.</notes>
</req>
```

## NFR-SEC-0005: Secrets from the environment

```xml
<req id="NFR-SEC-0005" type="NFR" level="System" ticketId="" classification="technical"
     source="Inferred" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>Secrets kept out of source control and logs</title>
  <statement>Basic credentials and database passwords shall be supplied to each project through environment configuration, and shall appear neither in tracked repository files nor in logs. Example configuration files may contain placeholder values only.</statement>
  <rationale>Committed or logged secrets leak permanently. Matches ARCHITECTURE#configuration.</rationale>
  <acceptance>
    <criteria id="NFR-SEC-0005.AC1" ears="ubiquitous" system="the repository" shall="contain no real Basic credential or password in any tracked file"/>
    <criteria id="NFR-SEC-0005.AC2" ears="event" when="a project starts and makes authenticated calls" system="the project's log" shall="contain no password and no Authorization header value"/>
    <criteria id="NFR-SEC-0005.AC3" ears="unwanted" if="a required secret is missing at startup" system="the affected project" shall="stop with an error naming the missing setting"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## Removed

```xml
<req id="NFR-SEC-0001" type="NFR" level="System" classification="technical" source="User" priority="Wont" verification="Test"
     status="Removed" approved_by="miztli melgoza" changed="2026-11-28" depends="" implementation="NotStarted">
  <title>Authorization server issues client-credentials tokens to registered clients</title>
  <notes>Removed 2026-11-28: OAuth2 client credentials replaced by Basic auth (NFR-SEC-0007) to avoid an extra architecture component.</notes>
</req>
<req id="NFR-SEC-0003" type="NFR" level="System" classification="technical" source="Inferred" priority="Wont" verification="Test"
     status="Removed" approved_by="miztli melgoza" changed="2026-11-28" depends="" implementation="NotStarted">
  <title>Operations require their declared OAuth scope</title>
  <notes>Removed 2026-11-28: no OAuth scopes; authorization is one known caller per layer (NFR-SEC-0007).</notes>
</req>
<req id="NFR-SEC-0004" type="NFR" level="System" classification="technical" source="Inferred" priority="Wont" verification="Test"
     status="Removed" approved_by="miztli melgoza" changed="2026-11-28" depends="" implementation="NotStarted">
  <title>Callers obtain and reuse tokens until near expiry</title>
  <notes>Removed 2026-11-28: no tokens with Basic auth.</notes>
</req>
<req id="NFR-SEC-0006" type="NFR" level="System" classification="technical" source="Inferred" priority="Wont" verification="Test"
     status="Removed" approved_by="miztli melgoza" changed="2026-11-28" depends="" implementation="NotStarted">
  <title>Access tokens name client, audience, scopes and expiry</title>
  <notes>Removed 2026-11-28: no tokens with Basic auth; caller separation now in NFR-SEC-0007.</notes>
</req>
```
