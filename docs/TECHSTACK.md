# TECHSTACK

> Purpose: technology stack per layer, detected (current) and planned (target).
> Content: current detection, target table with versions, version policy. Versions TBD unless stated.
> Style: terse bullets and table, greppable headers.

## Current (detected)

- Languages/frameworks: none (no source code)
- Package managers, build tools, runtimes: none
- Tracked content: Markdown requirements and state, `gain.json`, JetBrains IDE config (`.idea/`)

## Target (planned, not yet implemented)

Source: `requirements/initial-requirements.md`; decisions confirmed 2026-11-28. Architecture: `docs/ARCHITECTURE.md`.

| Layer | Technology | Version |
|---|---|---|
| UI | Next.js Multi-Zones, TypeScript (zones: shell, catalog, checkout); designs from Figma Make via Figma MCP | latest stable at scaffold |
| BFF | Node.js, TypeScript; REST/JSON, contract-first OpenAPI 3.1 | latest LTS at scaffold |
| Backend | Java 21, Spring Boot modular monolith, Gradle (wrapper committed); REST/JSON, contract-first OpenAPI | Java 21 (fixed); Spring Boot latest stable at scaffold |
| Workflow | Temporal.io (server + Java SDK worker in backend) | latest stable at scaffold |
| Database | PostgreSQL | latest stable at scaffold |
| Hosting | Local Docker Compose | latest stable at scaffold |
| Tests | TypeScript: Vitest (V8 coverage), React Testing Library, MSW. Java: JUnit 5, AssertJ, Mockito, Testcontainers, Temporal TestWorkflowEnvironment, JaCoCo. E2E: Playwright. Branch coverage >= 90% per project | latest stable at scaffold |
| Code quality | TypeScript: ESLint, Prettier. Java: Checkstyle, PMD (NcssCount) | latest stable at scaffold |
| AI tooling | Claude Code, Rosetta plugin | Rosetta 3.1.21 |

## Version policy

- Use latest stable/LTS at scaffolding time; pin exact versions then (lockfiles, build files, image tags) and record them in the table above. No floating `latest` tags.
