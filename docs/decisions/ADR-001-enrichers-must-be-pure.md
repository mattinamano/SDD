# ADR-001: Enrichers Must Be Pure Functions

**Status:** Accepted
**Date:** 2026-01-15

---

## Context

Early enricher implementations made HTTP calls to lookup services inside the Spark transform lambda.
This caused:
- Non-deterministic failures when the lookup service was unavailable (pipeline crashed mid-batch)
- Impossible-to-unit-test enrichers (required live service)
- Spark task serialization errors when HTTP clients were not serializable
- Unpredictable latency spikes causing trigger SLA breaches

---

## Decision

All enrichers must be **pure functions**: deterministic, no I/O, no side effects, no external calls inside `enrich()`.

Reference data required by an enricher must be:
1. Loaded **once at pipeline startup** (before `spark.streams.awaitAnyTermination()`)
2. Distributed as a **Spark broadcast variable** or passed as an immutable config map
3. Refreshed only by restarting the pipeline (acceptable given reference data change frequency)

---

## Consequences

**Positive:**
- Enrichers are trivially unit-testable with `spark.createDataset()`
- No external service dependency at runtime — pipeline resilience is independent of lookup services
- Spark can safely serialize and distribute enricher lambdas across executors

**Negative:**
- Reference data is stale until pipeline restart (acceptable: reference data changes infrequently)
- If reference data changes frequently (< 1 hour), this pattern needs revisiting — raise a new ADR

---

## Alternatives Considered

**mapPartitions with connection pool:** Each partition opens a connection to the lookup service.
Rejected: still couples pipeline availability to lookup service, and connection pooling is complex to manage in Spark.

**Async enrichment with external cache:** Enricher calls a sidecar cache (Redis).
Rejected: adds infrastructure dependency, serialization complexity, and does not eliminate I/O from the hot path.
