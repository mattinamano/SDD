---
mode: agent
description: Update specs/catalog.md and specs/types.md after implementing new components
---

Update the component catalog and type registry after implementing the pipeline at `specs/pipelines/${input:spec-file:pipeline-name}.md`.

**Steps:**
1. Read `specs/catalog.md` and `specs/types.md` (current state)
2. Read the spec to identify which components and types were marked "new"
3. Read the implemented source files for those new components/types

**Update `specs/catalog.md`:**
Add a row to the correct table for each new component:
- Class name, input type, output type, purpose, external dependency, config prefix

**Update `specs/types.md`:**
Add a type block for each new case class:
- All fields with types and one-line descriptions
- Which component produces this type

Only add entries — never modify existing ones.

Output: "Added N component(s) to catalog, M type(s) to types registry"
