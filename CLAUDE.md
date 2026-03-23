# CLAUDE.md — Spark Pipeline Project

## Pipeline Architecture
Every pipeline follows this strict structure:

```
Kafka Consumer → Decoder → Enricher(s) → Encoder → Publish Sink(s)
```

## Onboarding a New Pipeline
1. Create spec: `specs/pipelines/<pipeline-name>.md` (use `docs/sdd-template.md`)
2. Add config: `resources/pipelines/<pipeline-name>.conf`
3. Implement/reuse components in `src/`
4. Wire pipeline in `src/wiring/`
5. Register in `PipelineRegistry`
6. Add tests

## Key Docs
- `docs/sdd-template.md` — required format for all pipeline specs
- `specs/catalog.md` — all existing components (check before creating anything new)
- `specs/types.md` — all shared domain types (never redefine a type that exists here)
- `specs/pipelines/` — approved pipeline specs (source of truth for implementation)
- `specs/components/` — deep specs for individual reusable components
- `docs/testing.md` — test framework, patterns, and coverage requirements
- `docs/glossary.md` — canonical definitions for all domain and architecture terms
- `docs/decisions/` — ADRs explaining architectural constraints (read before proposing changes)
- `resources/pipelines/_template.conf` — copy this for every new pipeline config

## Conventions
- Specs in `specs/` are the source of truth — code must match the spec
- Each enricher is a pure transformation — no side effects
- Error handling strategy must be declared in spec section 6 before implementation
