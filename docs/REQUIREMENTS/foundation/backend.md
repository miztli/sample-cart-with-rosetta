# foundation/backend.md: Backend layer foundation (Spring Boot modular monolith)

> Area: BE. Shared rules also apply: shared-quality.md, shared-api.md (as provider), shared-security.md (accepts the bff credential). The backend makes no outbound REST calls, so shared-resilience.md breaker rules do not apply to it. Terms: ../GLOSSARY.md.

## NFR-MAIN-0300: Backend package structure

```xml
<req id="NFR-MAIN-0300" type="NFR" level="Subsystem" subsystem="backend" ticketId="" classification="technical"
     source="Inferred" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-29"
     depends="INT-API-0001"
     implementation="NotStarted">
  <title>Package structure of the backend</title>
  <statement>The backend shall keep its contract in backend/contract/, its generated code in a generated-code folder outside hand-written sources, and its hand-written code under one root package with one package per module (catalog, cart, order, payment) plus shared. Each module package contains:
    the module root package: the module's public API for other modules (interfaces and data types only);
    web: REST controllers implementing interfaces generated from the contract;
    application: use cases;
    domain: entities and business rules;
    persistence: database access;
    workflow: workflow and activity definitions (order module only).
  shared contains errors, security, correlation and configuration. Dependency direction inside a module: web -> application -> domain; persistence and workflow -> application and domain; domain depends on no other layer and no web or persistence framework type.</statement>
  <rationale>User asked for a defined package structure. Package-by-module matches the confirmed modular monolith (A10); layering inside a module keeps business rules testable without the web or database.</rationale>
  <acceptance>
    <criteria id="NFR-MAIN-0300.AC1" ears="unwanted" if="a class in a domain package imports a web, persistence or workflow class" system="the backend build" shall="fail an architecture test"/>
    <criteria id="NFR-MAIN-0300.AC2" ears="unwanted" if="a class in an application package imports a web class" system="the backend build" shall="fail an architecture test"/>
    <criteria id="NFR-MAIN-0300.AC3" ears="unwanted" if="a hand-written class is placed in the generated-code folder" system="the backend build" shall="fail"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes>Module `payment` is the payment-mock module of ARCHITECTURE. Root package name decided at scaffolding. Generated-code folder: the build tool's generated-sources output (build/generated/openapi/ for Gradle, target/generated-sources/openapi/ for Maven), regenerated on every build and not committed.</notes>
</req>
```

## NFR-MAIN-0301: Module boundary enforcement

```xml
<req id="NFR-MAIN-0301" type="NFR" level="Subsystem" subsystem="backend" ticketId="" classification="technical"
     source="Documentation" priority="Must" verification="Test"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="NFR-MAIN-0300"
     implementation="NotStarted">
  <title>Modules use each other only through public module APIs</title>
  <statement>A backend module shall use another module only through that module's root package. Module dependencies shall have no cycles. shared may be used by every module and uses no module.</statement>
  <rationale>Keeps modules independently changeable and extractable into services later; rule from ARCHITECTURE#boundaries made enforceable.</rationale>
  <acceptance>
    <criteria id="NFR-MAIN-0301.AC1" ears="unwanted" if="a class in order imports a class from cart.persistence" system="the backend build" shall="fail an architecture test"/>
    <criteria id="NFR-MAIN-0301.AC2" ears="unwanted" if="cart depends on order and order depends on cart" system="the backend build" shall="fail an architecture test"/>
    <criteria id="NFR-MAIN-0301.AC3" ears="event" when="order calls an interface in the cart root package" system="the backend build" shall="pass the architecture test"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes></notes>
</req>
```

## DATA-BE-0300: Table ownership per module

```xml
<req id="DATA-BE-0300" type="DATA" level="Subsystem" subsystem="backend" ticketId="" classification="technical"
     source="Documentation" priority="Must" verification="Inspection"
     status="Approved" approved_by="miztli melgoza" changed="2026-11-28"
     depends="NFR-MAIN-0301"
     implementation="NotStarted">
  <title>Each table is owned by exactly one module</title>
  <statement>Every database table shall be owned by exactly one backend module, and only that module's persistence package shall read or write it.</statement>
  <rationale>ARCHITECTURE#boundaries: modules interact through module APIs, not each other's tables.</rationale>
  <acceptance>
    <criteria id="DATA-BE-0300.AC1" ears="ubiquitous" system="the persistence code of each module" shall="reference only tables owned by that module"/>
  </acceptance>
  <implementationNotes></implementationNotes>
  <notes>Ownership mechanism (e.g. schema per module) decided in tech specs.</notes>
</req>
```
