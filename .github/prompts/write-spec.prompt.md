---
mode: ask
description: Draft a new pipeline SDD spec from requirements
---

Draft a new pipeline SDD spec from the requirements below.

**Before writing:**
- Read `docs/sdd-template.md` for the required structure
- Read `specs/catalog.md` to identify reusable components (mark them "existing — ClassName")
- Read `specs/types.md` to identify reusable types
- Read `specs/pipelines/example-pipeline.md` as a style reference

**Requirements:**
${input:requirements:Describe the pipeline: input topic, transformations needed, output targets}

**Output:**
Write the spec to `specs/pipelines/${input:pipeline-name:pipeline-name}.md`.

Fill every section — no placeholders. For enricher transformation rules (section 6), be precise enough that a developer can implement without asking questions.

After writing, list:
- Components reused from catalog
- Components that need to be newly built
- Types reused from registry
- Types that need to be newly defined
- Open questions added to section 12
