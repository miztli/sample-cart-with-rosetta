# GLOSSARY.md: Shared requirement terms

> One meaning per term. Business terms: ../CONTEXT.md#glossary.

- Project: one independently built unit: web/shell, web/catalog, web/checkout, bff, backend.
- Layer: web, bff, or backend.
- Zone: one Next.js application inside web (shell, catalog, checkout).
- Web server: server-side part of a zone (server rendering, server actions, route handlers). Not the browser.
- Browser-side code: JavaScript of a zone executed in the shopper's browser.
- Placeholder route: minimal route per zone that exists for the E2E smoke test until feature pages replace it.
- Receiving layer: the bff or backend handling an incoming request.
- Caller: the web server or bff when making an outbound REST call.
- Hop: one call step in a request chain: browser -> web server, web server -> bff, bff -> backend.
- REST integration: one outbound HTTP call path from one project to one target: web server -> bff, bff -> backend.
- Contract: the OpenAPI 3.1 file defining one HTTP API (bff or backend).
- Health operation: contract operation reporting that a project is running; the only public operation (no credential).
- Generated code: source produced by a tool from a contract, not edited by hand.
- Generated-code folder: the folder per project holding all generated code (NFR-MAIN-0100, NFR-MAIN-0200, NFR-MAIN-0300); excluded from coverage, formatting and lint.
- Unit test: test of one unit of code with all collaborators replaced by test doubles; no network, database or other service.
- Integration test: test of one project through its external boundary with real infrastructure and other layers stubbed per contract.
- E2E test: test driving a real browser against the full running stack with no stubs.
- Counted line: a source line that is neither blank nor comment-only; the unit of the size limits (NFR-MAIN-0005).
- Sized function: a named function or method, measured from its signature line to its closing brace; anonymous functions, arrow functions and lambdas count toward the enclosing sized function.
- Size-limited file: a hand-written production source file; excludes test code, the generated-code folder, configuration files, type-declaration files and database migrations.
- Branch coverage: share of decision outcomes (each side of every condition) executed by tests.
- Basic credential: username and password sent with HTTP Basic authentication; one per caller (web server, bff).
- Expected caller: the only caller a receiving layer accepts: the web server for the bff, the bff for the backend.
- Correlation ID: identifier created per incoming browser request and carried through every layer, log entry and error response.
- Circuit breaker: per-integration guard that stops calling a failing target for a set time and fails fast instead.
- Timeout: maximum time a caller waits for an outbound call; set per hop.
- Local runtime: Docker Compose environment running all projects and infrastructure.
- Standalone mode: one project started natively with its own toolchain (Node.js or Java), outside Docker Compose.
- payment module: the backend module named payment-mock in ARCHITECTURE.
