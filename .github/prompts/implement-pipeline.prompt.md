---
mode: agent
description: Implement a pipeline from an approved SDD spec
---

Implement the pipeline defined in `specs/pipelines/${input:spec-file:pipeline-name}.md`.

**Read first (in this order):**
1. The pipeline spec — source of truth
2. `specs/catalog.md` — which components to reuse vs create
3. `specs/types.md` — which types to reuse vs create
4. `docs/decisions/` — all ADRs (constraints you must not violate)

**Implementation order:**
1. New types (add to shared types module, update `specs/types.md`)
2. New decoder (if spec section 5 says "new")
3. New enrichers in order (if spec section 6 says "new")
4. New encoder (if spec section 7 says "new")
5. New sinks (if spec section 8 says "new")
6. Pipeline wiring file
7. Config file (copy `resources/pipelines/_template.conf`, fill from spec section 9)
8. Register in PipelineRegistry

**Rules:**
- If marked "existing" in spec: import it, do not rewrite it
- Enrichers must be pure — no I/O inside transform (ADR-001)
- Decoder owns all error handling (ADR-002)
- Config keys must exactly match spec section 9
- Stop and ask if any spec section is ambiguous
