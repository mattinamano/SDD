---
mode: agent
description: Write tests for a pipeline based on its SDD spec
---

Write tests for the pipeline defined in `specs/pipelines/${input:spec-file:pipeline-name}.md`.

**Read first:**
- `docs/testing.md` — mandatory: follow these frameworks and patterns exactly
- The pipeline spec sections 5 (Decoder), 6 (Enrichers), 10 (Error Handling), 11 (Test Plan)
- `specs/types.md` — use existing types for test fixtures

**Write:**
- Unit test per component → `src/test/scala/pipeline/unit/<type>/<ClassName>Spec.scala`
- Integration test → `src/test/scala/pipeline/integration/<PipelineName>IntegrationSpec.scala`

**Each test must:**
- Be named to clearly map to the spec requirement it covers
- Use `DatasetSuiteBase` for enricher tests
- Use `EmbeddedKafka` for integration tests
- Never mock Spark, Kafka, or Schema Registry

**Cover every item in spec section 11.** After writing, output which checklist items are now covered.
