# ADR-002: Decoder Owns All Parse Error Handling

**Status:** Accepted
**Date:** 2026-01-22

---

## Context

When a Kafka message cannot be parsed (corrupt Avro, schema mismatch, truncated bytes), the pipeline must decide:
fail-fast, skip silently, or dead-letter the record.

Initially this logic was scattered: some pipelines had try/catch in enrichers, some let Spark propagate the exception and crash the query, some dropped records silently with no observability.

---

## Decision

**The Decoder is the single owner of parse error handling.**

- Enrichers, encoders, and sinks operate on `Dataset[A]` — by the time a record reaches them, it is guaranteed to be a valid `A`. They never handle parse errors.
- Every decoder implementation must declare one of three strategies (specified in pipeline spec section 5):
  - `dead-letter` — write `DeadLetterRecord` to DLQ topic/path, continue processing
  - `skip` — drop record, increment error metric, continue (only if data loss is approved in spec)
  - `fail-fast` — throw exception, crash query (dev/test only)
- The strategy is configured via `decoder.error-strategy` in the pipeline config, defaulting to `dead-letter`.

---

## Consequences

**Positive:**
- Enrichers stay pure — no defensive null-checking or try/catch needed
- Error handling is testable in one place (decoder unit test)
- Observability is centralised — DLQ record count is the single metric for data quality issues
- Pipeline never silently loses data without a trace

**Negative:**
- Decoder implementations are slightly more complex (must handle errors explicitly)
- DLQ infrastructure (topic or S3 path) must be provisioned before pipeline deployment

---

## Alternatives Considered

**Schema validation at consumer level:** Reject messages before decoding.
Rejected: consumer operates on raw bytes and has no schema context.

**Enricher-level null guards:** Each enricher handles missing fields defensively.
Rejected: pollutes pure business logic with infrastructure concerns, and errors still go unobserved.
