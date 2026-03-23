# Glossary

Domain and architectural terms used across specs and code.
When writing specs, use these terms precisely and consistently.

---

## Pipeline Terms

**Pipeline**
A complete streaming data flow from a Kafka source to one or more output sinks.
Each pipeline is declared as a `PipelineDefinition` and has a unique `pipeline.<domain>.<name>` ID.

**Stage**
One discrete step in the pipeline: Consumer, Decoder, Enricher, Encoder, or Sink.
Each stage is independently testable and implements a contract interface.

**Consumer**
The entry stage. Reads raw bytes from Kafka. Knows nothing about message content.
Responsible for: topic connection, offset management, trigger configuration.

**Decoder**
Converts raw Kafka bytes into a typed Scala case class (`Dataset[A]`).
Owns all parse error handling — downstream stages never receive corrupt records.

**Enricher**
A pure transformation on a typed Dataset.
"Pure" means: deterministic, no I/O, no side effects, no external calls at transform time.
Reference data must be loaded before the stream starts (broadcast variable or config).

**Encoder**
Serializes the enriched domain type into the output format (Avro, JSON, Parquet).
Owns output schema registration with the schema registry.

**Sink**
Writes the encoded DataFrame to a target system.
Owns: output mode, trigger interval, checkpoint location, retry config.

---

## Error Handling Terms

**Dead-Letter Queue (DLQ)**
A Kafka topic or S3 path where unprocessable records are written instead of being dropped or crashing the pipeline.
Every decoder must declare a DLQ strategy in the pipeline spec.

**Dead-Letter Record**
A `DeadLetterRecord` (see `specs/types.md`) containing the original bytes plus error metadata.
Always includes: original topic, offset, error class, error message, pipeline ID.

**Fail-Fast**
Error strategy where a single bad record stops the streaming query.
Only acceptable in dev/test environments. Never in production pipelines.

**Skip + Log**
Error strategy where the bad record is dropped and a metric is incremented.
Only acceptable when data loss is explicitly approved in the pipeline spec.

**DLQ + Continue**
Preferred production error strategy: write failed record to DLQ, continue processing.

---

## Data Terms

**Event**
A domain record decoded from Kafka. Immutable snapshot of something that happened.
Named as noun + `Event` (e.g. `OrderEvent`, `PaymentEvent`).

**Enrichment**
The act of adding derived or reference fields to an event without changing its identity.
An enrichment never removes fields — it only adds them.

**Reference Data**
A relatively static lookup dataset (customer tiers, geo mappings, product catalog).
Always loaded at pipeline startup as a broadcast variable, never fetched inside a transform.

**Compacted Topic**
A Kafka topic with cleanup.policy=compact — retains only the latest value per key.
Used to distribute reference data that must be available at pipeline startup.

---

## Infrastructure Terms

**Checkpoint**
Spark Structured Streaming state persisted to HDFS/S3 that enables exactly-once processing and recovery after failure.
Each sink has its own checkpoint location — never share checkpoints between sinks.

**Trigger**
Controls how often a streaming micro-batch runs.
`ProcessingTime("30 seconds")` — fixed interval.
`Once` — run one batch then stop (used in tests and backfill jobs).

**Output Mode**
- `append` — only new rows written per trigger (default for event streams)
- `update` — only changed rows written (requires stateful aggregation)
- `complete` — full result table written each trigger (only for aggregations)

**Consumer Group**
Kafka consumer group ID. Must be unique per pipeline per environment.
Convention: `<pipeline-name>-cg` (e.g. `order-enrichment-cg`).

---

## Spec Terms

**SDD (Spec-Driven Development)**
The practice of writing a complete pipeline specification before writing any code.
The spec is the source of truth — code must match the spec, not the other way around.

**Component Catalog**
`specs/catalog.md` — the registry of all existing reusable components.
Check here before creating a new implementation.

**ADR (Architecture Decision Record)**
A short document recording a significant architectural decision, its context, and the reasoning.
Stored in `docs/decisions/`. Read ADRs before proposing changes to the architecture.
