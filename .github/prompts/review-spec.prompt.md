---
mode: ask
description: Review a pipeline spec for completeness before implementation
---

Review the pipeline spec at `specs/pipelines/${input:spec-file:pipeline-name}.md` for completeness and correctness.

**Before reviewing:**
- Read `docs/sdd-template.md` to know what every section must contain
- Read `specs/catalog.md` to verify components marked "existing" actually exist
- Read `specs/types.md` to verify types referenced in the spec exist

**Check for:**

1. **Completeness** — every template section is filled, no placeholder text
2. **Type consistency** — enricher chain: output of enricher N matches input of enricher N+1
3. **Catalog alignment** — "existing" components are in the catalog with matching signatures
4. **Config completeness** — section 9 has all keys needed by each component
5. **Implementability** — enricher transformation rules are precise (no ambiguity)
6. **Test plan** — section 11 has at least one edge case per enricher and a DLQ test if applicable

**Report findings as:**
- **BLOCKER** — cannot implement correctly without resolving
- **WARNING** — implementable but may diverge from intent
- **INFO** — minor gap or suggestion

End with: `APPROVED` or `NEEDS REVISION`
