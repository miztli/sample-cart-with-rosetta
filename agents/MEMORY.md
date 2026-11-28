# AGENT MEMORY

Generalized reusable lessons from agent sessions.
Root causes converted into preventive rules, not incident-specific notes.
Entries are h3 headers with [ACTIVE|RETIRED] status.
Content: brief, grep-friendly, MECE across sections. 
Style: one-liner per entry, optional sub-bullets for context.
Keep template entries so that AI knows how to fill them in later on.

## Preventive Rules

### <Generalized Preventive Rule> [ACTIVE|RETIRED]
[Root cause, Reasons, Problems]

### Check IMPLEMENTATION.md before assuming code exists [ACTIVE]
- Greenfield repo; ARCHITECTURE.md describes target state, not built state.

### Never turn an ASSUMPTIONS.md proposal into a decision silently [ACTIVE]
- Proposals are unconfirmed; ask the user, then record the answer in the target file.

## What Worked

### <Generalized What Worked> [ACTIVE|RETIRED]
[Root cause, Reasons, Problems]

## What Failed

### <Generalized What Failed> [ACTIVE|RETIRED]
[Hypothesis, Root cause, Reasons, Problems]

## Discoveries

### <Generalized Discovery> [ACTIVE|RETIRED]
[Usage, Reasons, Problems]

### CODEMAP.md is generated, not hand-edited [ACTIVE]
- Regenerate with `bash agents/TEMP/gen-codemap.sh` after adding/removing files; script is git-ignored (ASSUMPTIONS A27).
