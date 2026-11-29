# TODO

> Purpose: backlog of large improvements and pending setup work for the workspace (not feature tickets; those go to GitHub Issues).
> Content: one h3 per entry; header = `<priority> | <when> | <what> | <where>`; body = details and refs.
> Style: terse; remove entry when done and log it in `agents/IMPLEMENTATION.md`.

## Entry template

### <HIGH|MEDIUM|LOW> | <trigger or date> | <what> | <file or area>
- Details, refs (`docs/ASSUMPTIONS.md` IDs, issues).

## Open

### HIGH | before UI work | Verify Figma MCP access to the Figma Make file | ARCHITECTURE.md#styling
- `gain.json` `ux_project` is a Make file (not Design); confirm design-to-code tooling works with it. A19 remainder: CSS approach, tokens.

### HIGH | next | Tech specs for foundation | plans/
- Step 1 of 3. All decisions made: backend build tool (Gradle), correlation header `X-Correlation-Id`, Basic credential env vars (ARCHITECTURE#configuration), line-counting rule (GLOSSARY), test frameworks (A25), backend generated-code folder (build output).

### HIGH | after foundation tech specs | Scaffold web/{shell,catalog,checkout}, bff/, backend/ + Docker Compose; pin exact versions; per-service build/test commands | ARCHITECTURE.md#how-tos
- Step 2 of 3. Implements `docs/REQUIREMENTS/foundation/`. Layout: ARCHITECTURE.md#workspace-structure. Versions: TECHSTACK.md#version-policy. Then regenerate CODEMAP, fill DEPENDENCIES.

### HIGH | after foundation is set up | Author approved requirements for the 4 pages | docs/REQUIREMENTS/
- Step 3 of 3 (user decision 2026-11-29: page requirements follow the foundation setup). Source: `requirements/initial-requirements.md` + decisions in `docs/CONTEXT.md`; use Rosetta requirements-authoring-flow.

### LOW | anytime | Make CODEMAP generator durable | agents/TEMP/gen-codemap.sh
- A27. Git-ignored and hard-codes an absolute path.

### LOW | later | Add CI pipeline | gain.json `build_management`
- A23. None for now by user choice.
