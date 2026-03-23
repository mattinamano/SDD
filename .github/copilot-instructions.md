# GitHub Copilot Instructions

## Project: Spark Pipeline (SDD)

Every pipeline follows this strict structure:

```
Kafka Consumer → Decoder → Enricher(s) → Encoder → Publish Sink(s)
```

---

## Before writing any code

1. Check `specs/catalog.md` — use existing components before creating new ones
2. Check `specs/types.md` — use existing types before defining new ones
3. Read the pipeline spec in `specs/pipelines/` — it is the source of truth
4. Read `docs/glossary.md` for domain term definitions
5. Read ADRs in `docs/decisions/` before proposing architectural changes

---

## Mandatory constraints

- **Enrichers are pure functions** — no I/O, no external calls inside the transform (see ADR-001)
- **Decoders own all error handling** — enrichers never catch parse errors (see ADR-002)
- **Config keys** must match those defined in the pipeline spec section 9
- **Dead-letter strategy** must be declared in the spec before implementation

---

## Key file locations

| What | Where |
|------|-------|
| Component catalog | `specs/catalog.md` |
| Domain types | `specs/types.md` |
| Pipeline specs | `specs/pipelines/<name>.md` |
| Component specs | `specs/components/<name>.md` |
| SDD template | `docs/sdd-template.md` |
| Test conventions | `docs/testing.md` |
| Config template | `resources/pipelines/_template.conf` |

---

## Onboarding a new pipeline

1. Copy `docs/sdd-template.md` → `specs/pipelines/<name>.md` and fill every section
2. Copy `resources/pipelines/_template.conf` → `resources/pipelines/<name>.conf`
3. Implement only components marked "new" in the spec — reuse everything else from catalog
4. Wire pipeline in `src/wiring/`
5. Register in `PipelineRegistry`
6. Write tests following `docs/testing.md`
7. Update `specs/catalog.md` and `specs/types.md` with any new components/types
