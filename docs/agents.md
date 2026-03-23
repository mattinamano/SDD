# Agents

Specialized sub-agents for the SDD pipeline workflow.
Defined in `.claude/agents/` — automatically available to Claude Code in this project.

---

## Available Agents

### `spec-writer`
**When to use:** Starting a new pipeline from scratch.
Drafts a complete SDD spec from a plain-English requirements description.
Checks the catalog and type registry to maximise component reuse.

**Invoke:**
> "Use the spec-writer to draft a spec for a pipeline that consumes user-click-events, enriches with session data, and publishes to enriched-clicks and S3."

---

### `spec-reviewer`
**When to use:** A spec has been written or updated and is ready for review before implementation.
Validates completeness, type consistency, and implementability.
Returns APPROVED or NEEDS REVISION with specific blockers.

**Invoke:**
> "Use the spec-reviewer to review specs/pipelines/user-clicks-pipeline.md"

---

### `pipeline-implementer`
**When to use:** Spec is APPROVED. Ready to write code.
Implements all new components, wiring, and config in the correct order.
Skips components marked "existing" in the spec.

**Invoke:**
> "Use the pipeline-implementer to implement specs/pipelines/user-clicks-pipeline.md"

---

### `test-writer`
**When to use:** Implementation is complete. Need tests.
Writes unit and integration tests derived from spec section 11.
Follows `docs/testing.md` conventions exactly.

**Invoke:**
> "Use the test-writer to write tests for specs/pipelines/user-clicks-pipeline.md"

---

### `catalog-updater`
**When to use:** After a pipeline is implemented with new components or types.
Updates `specs/catalog.md` and `specs/types.md` so future pipelines can discover and reuse them.

**Invoke:**
> "Use the catalog-updater to update the catalog after implementing the user-clicks pipeline"

---

## Recommended Workflow

```
1. Requirements arrive
        │
        ▼
   spec-writer  →  specs/pipelines/<name>.md (draft)
        │
        ▼ (human review)
        │
   spec-reviewer  →  APPROVED / NEEDS REVISION
        │
        ▼ (approved)
        │
   pipeline-implementer  →  source code + config
        │
        ▼
   test-writer  →  unit + integration tests
        │
        ▼
   catalog-updater  →  specs/catalog.md + specs/types.md updated
```

---

## Agent Definitions
Agent files are in `.claude/agents/`. Check them into version control so the whole team shares them.

| File | Model | Tools |
|------|-------|-------|
| `.claude/agents/spec-writer.md` | sonnet | Read, Grep, Glob, Write |
| `.claude/agents/spec-reviewer.md` | sonnet | Read, Grep, Glob |
| `.claude/agents/pipeline-implementer.md` | sonnet | Read, Grep, Glob, Edit, Write |
| `.claude/agents/test-writer.md` | sonnet | Read, Grep, Glob, Edit, Write |
| `.claude/agents/catalog-updater.md` | haiku | Read, Grep, Glob, Edit |
