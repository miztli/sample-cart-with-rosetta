# foundation/shared-quality.md: Testing, coverage, and coding standards for every project

> Area: FND. Applies to every project: web/shell, web/catalog, web/checkout, bff, backend. Generated-code folders: NFR-MAIN-0100, NFR-MAIN-0200, NFR-MAIN-0300. Terms: ../GLOSSARY.md.

## NFR-MAIN-0001: Branch coverage threshold

```xml
<req id="NFR-MAIN-0001" type="NFR" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>Branch coverage threshold per project</title>
  <statement>Each project shall reach branch coverage of at least 90%, measured over unit and integration tests together. Files in the project's generated-code folder are excluded from measurement. E2E tests do not count toward coverage. The project build shall fail when coverage is below the threshold.</statement>
  <rationale>Branch coverage exposes untested conditions that line coverage hides. 90% branch and the generated-code exclusion are user decisions. Measured per project so one well-tested project cannot hide another.</rationale>
  <acceptance>
    <criteria id="NFR-MAIN-0001.AC1" ears="unwanted" if="branch coverage is 89.9% or lower" system="the project build" shall="fail and print the measured value and the 90% threshold"/>
    <criteria id="NFR-MAIN-0001.AC2" ears="state" while="branch coverage is exactly 90.0%" system="the project build" shall="pass the coverage gate"/>
    <criteria id="NFR-MAIN-0001.AC3" ears="ubiquitous" system="the coverage report" shall="list no file from the generated-code folder"/>
    <criteria id="NFR-MAIN-0001.AC4" ears="event" when="a branch is covered only by an integration test" system="the coverage report" shall="count that branch as covered"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-MAIN-0002: Unit test isolation

```xml
<req id="NFR-MAIN-0002" type="NFR" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>Isolated unit tests in every project</title>
  <statement>Each project shall have unit tests that run without network access, database, file system writes outside a temporary folder, or any other running service. Collaborators of the unit under test are replaced by test doubles.</statement>
  <rationale>Isolation keeps unit tests fast and runnable on any machine. Dependency behavior is covered by integration tests (NFR-MAIN-0003).</rationale>
  <acceptance>
    <criteria id="NFR-MAIN-0002.AC1" ears="state" while="network access is disabled and no containers run" system="each project's unit test command" shall="pass all unit tests"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-MAIN-0003: Integration tests with real dependencies

```xml
<req id="NFR-MAIN-0003" type="NFR" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="INT-API-0001"
     implementation="NotStarted">
  <title>Integration tests against real dependencies</title>
  <statement>Each project shall have integration tests that exercise the project through its external boundary (HTTP API or rendered route) with real infrastructure dependencies started by the test run. Other layers are replaced by HTTP stubs that respond according to that layer's contract. Integration tests shall not require services started manually beforehand.</statement>
  <rationale>Mocks of databases and workflow engines hide real query, transaction, and serialization behavior. Stubbing other layers at HTTP level keeps each project testable alone while still checking the real wire format.</rationale>
  <acceptance>
    <criteria id="NFR-MAIN-0003.AC1" ears="ubiquitous" system="backend integration tests" shall="run against a real PostgreSQL instance and a Temporal test environment started by the test run"/>
    <criteria id="NFR-MAIN-0003.AC2" ears="ubiquitous" system="bff integration tests" shall="call the bff over HTTP with the backend replaced by a stub serving responses valid against the backend contract"/>
    <criteria id="NFR-MAIN-0003.AC3" ears="ubiquitous" system="web integration tests" shall="exercise server-side routes and server actions with the bff replaced by a stub serving responses valid against the bff contract"/>
    <criteria id="NFR-MAIN-0003.AC4" ears="state" while="only the container runtime is started on the machine" system="each project's integration test command" shall="start its dependencies, run the tests, and stop the dependencies"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes>PostgreSQL and Temporal are confirmed stack (TECHSTACK), named for testability.</notes>
</req>
```

## NFR-MAIN-0004: Formatting gate

```xml
<req id="NFR-MAIN-0004" type="NFR" level="System" ticketId="" classification="technical"
     source="Inferred" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>Automated formatting gate</title>
  <statement>Each project shall commit one formatter configuration, and the project build shall fail when any hand-written source file differs from the formatter's output. The generated-code folder is excluded.</statement>
  <rationale>Machine-enforced formatting removes style debate from review and keeps code written by humans and AI agents uniform (user goal: readability).</rationale>
  <acceptance>
    <criteria id="NFR-MAIN-0004.AC1" ears="unwanted" if="one hand-written file is not formatted per the configuration" system="the project build" shall="fail and name the file"/>
    <criteria id="NFR-MAIN-0004.AC2" ears="state" while="a generated file is not formatted" system="the project build" shall="pass the formatting gate"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-MAIN-0008: Lint gate

```xml
<req id="NFR-MAIN-0008" type="NFR" level="System" ticketId="" classification="technical"
     source="Inferred" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>Automated lint gate</title>
  <statement>Each project shall commit one linter configuration, and the project build shall fail on any lint violation in hand-written code. An inline suppression of a rule shall carry a written reason on the same line. Rules enforcing NFR-MAIN-0005 and the dependency-direction rules of NFR-MAIN-0100, NFR-MAIN-0200 and NFR-MAIN-0301 shall not be suppressible.</statement>
  <rationale>Lint catches defects and unreadable patterns automatically. Hard limits set by the user lose meaning if they can be silenced.</rationale>
  <acceptance>
    <criteria id="NFR-MAIN-0008.AC1" ears="unwanted" if="one lint violation exists in hand-written code" system="the project build" shall="fail and report the rule and location"/>
    <criteria id="NFR-MAIN-0008.AC2" ears="unwanted" if="a suppression has no reason text" system="the project build" shall="fail"/>
    <criteria id="NFR-MAIN-0008.AC3" ears="unwanted" if="a suppression targets a complexity or size rule" system="the project build" shall="fail"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-MAIN-0005: Complexity and size limits

```xml
<req id="NFR-MAIN-0005" type="NFR" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-29"
     depends="NFR-MAIN-0008"
     implementation="NotStarted">
  <title>Code complexity and size limits</title>
  <statement>In hand-written production code of each project (test code excluded), every function or method shall have cyclomatic complexity of at most 10 and at most 50 lines, and every file shall have at most 400 lines. Violations fail the build as lint violations.</statement>
  <rationale>Small units are easier to read, test to 90% branch coverage, and extend. Thresholds set by user. One unit because the three limits form one size budget enforced by one gate.</rationale>
  <acceptance>
    <criteria id="NFR-MAIN-0005.AC1" ears="unwanted" if="a function has cyclomatic complexity 11" system="the project build" shall="fail"/>
    <criteria id="NFR-MAIN-0005.AC2" ears="state" while="every function has complexity 10 or less and 50 lines or less" system="the project build" shall="pass the complexity gate"/>
    <criteria id="NFR-MAIN-0005.AC3" ears="unwanted" if="a function has 51 lines" system="the project build" shall="fail"/>
    <criteria id="NFR-MAIN-0005.AC4" ears="unwanted" if="a file has 401 lines" system="the project build" shall="fail"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes>Counting terms: Counted line, Sized function, Size-limited file (../GLOSSARY.md). Tools: ESLint max-lines and max-lines-per-function (skipBlankLines, skipComments) for TypeScript; Checkstyle MethodLength (countEmpty=false) and PMD NcssCount for Java.</notes>
</req>
```

## NFR-MAIN-0006: One build and one test command

```xml
<req id="NFR-MAIN-0006" type="NFR" level="System" ticketId="" classification="technical"
     source="Inferred" priority="Must" verification="Demo"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>Single full-check command per project</title>
  <statement>Each project shall expose one command that runs every build gate defined for that project (formatting, lint, type check, unit tests, integration tests, coverage) and exits non-zero when any gate fails, plus one command per test level (unit, integration). The commands shall be documented for developers.</statement>
  <rationale>Gates only protect quality when one command runs all of them; developers and AI agents need the same entry point.</rationale>
  <acceptance>
    <criteria id="NFR-MAIN-0006.AC1" ears="unwanted" if="any single gate fails" system="the full-check command" shall="exit with a non-zero status naming the failed gate"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-MAIN-0007: Static type checking

```xml
<req id="NFR-MAIN-0007" type="NFR" level="System" ticketId="" classification="technical"
     source="User" priority="Should" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>Strict static type checking</title>
  <statement>Web and bff source shall be type-checked with implicit untyped values treated as errors. Backend compilation shall treat compiler warnings as errors. The project build shall fail on any type error or compiler warning.</statement>
  <rationale>Types make code readable and safe to extend, and let generated contract clients catch API mismatches at build time.</rationale>
  <acceptance>
    <criteria id="NFR-MAIN-0007.AC1" ears="unwanted" if="a value in web or bff source has an implicit untyped type" system="the project build" shall="fail"/>
    <criteria id="NFR-MAIN-0007.AC2" ears="unwanted" if="backend code produces a compiler warning" system="the backend build" shall="fail"/>
    <criteria id="NFR-MAIN-0007.AC3" ears="unwanted" if="consumer code reads a field absent from the generated contract types" system="the consumer build" shall="fail"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes>Web and bff are written in TypeScript.</notes>
</req>
```

## NFR-PORT-0001: Docker Compose is the only required runtime

```xml
<req id="NFR-PORT-0001" type="NFR" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Demo"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends=""
     implementation="NotStarted">
  <title>Full stack starts with Docker Compose alone</title>
  <statement>The full stack (all zones, bff, backend, PostgreSQL, Temporal) shall start with one documented Docker Compose command on a machine whose only installed prerequisite is a container runtime with Docker Compose. No other deployment target is required.</statement>
  <rationale>User decision: Docker Compose is the only required runtime; one command keeps the learning setup simple and is the environment the E2E suite runs against.</rationale>
  <acceptance>
    <criteria id="NFR-PORT-0001.AC1" ears="event" when="a developer runs the documented Compose command on a clean machine with only the container runtime installed" system="the local runtime" shall="start every service and report each one healthy"/>
    <criteria id="NFR-PORT-0001.AC2" ears="unwanted" if="a service fails its health check at startup" system="the local runtime" shall="report the failing service by name"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## NFR-PORT-0002: Standalone start per project

```xml
<req id="NFR-PORT-0002" type="NFR" level="System" ticketId="" classification="technical"
     source="User" priority="Must" verification="Demo"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="NFR-PORT-0001"
     implementation="NotStarted">
  <title>Each project starts standalone with its own toolchain</title>
  <statement>Each project (web/shell, web/catalog, web/checkout, bff, backend) shall have written instructions to start it natively with its own toolchain, outside Docker Compose. The instructions list: required toolchain and version; every environment variable with its meaning and a placeholder example; the other services it needs and the command to start only those through Docker Compose; the start command; and how to check that it runs.</statement>
  <rationale>User requirement: working on one service should not require running it in a container; native runs give faster feedback and debugger access.</rationale>
  <acceptance>
    <criteria id="NFR-PORT-0002.AC1" ears="event" when="a developer follows the backend instructions with only PostgreSQL and Temporal started through the documented Compose command" system="the backend" shall="start natively and answer its health operation with 2xx"/>
    <criteria id="NFR-PORT-0002.AC2" ears="event" when="a developer follows the bff instructions with the backend running" system="the bff" shall="start natively and answer its health operation with 2xx"/>
    <criteria id="NFR-PORT-0002.AC3" ears="event" when="a developer follows a zone's instructions with the bff running" system="the zone" shall="start natively and serve its placeholder route with HTTP 200"/>
    <criteria id="NFR-PORT-0002.AC4" ears="ubiquitous" system="each project's instructions" shall="list every environment variable the project reads"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes>Instructions location (e.g. each project's README) decided at scaffolding.</notes>
</req>
```
