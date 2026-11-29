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

### HIGH | before first feature | Author approved requirements for the 4 pages | docs/REQUIREMENTS/
- Source: `requirements/initial-requirements.md` + decisions in `docs/CONTEXT.md`; use Rosetta requirements-authoring-flow. Foundation requirements done (`docs/REQUIREMENTS/foundation/`); page requirements pending.

### HIGH | before scaffolding | Tech specs for foundation | plans/
- Decide: backend build tool (Gradle or Maven). Done: correlation header `X-Correlation-Id`, Basic credential env vars (ARCHITECTURE#configuration), line-counting rule (GLOSSARY), test frameworks (A25), backend generated-code folder (build output).

### MEDIUM | at scaffolding | Scaffold web/{shell,catalog,checkout}, bff/, backend/ + Docker Compose; pin exact versions; per-service build/test commands | ARCHITECTURE.md#how-tos
- Layout: ARCHITECTURE.md#workspace-structure. Versions: TECHSTACK.md#version-policy. Then regenerate CODEMAP, fill DEPENDENCIES.

### LOW | anytime | Make CODEMAP generator durable | agents/TEMP/gen-codemap.sh
- A27. Git-ignored and hard-codes an absolute path.

### LOW | later | Add CI pipeline | gain.json `build_management`
- A23. None for now by user choice.
