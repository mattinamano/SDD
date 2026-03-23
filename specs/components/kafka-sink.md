# Component Spec — KafkaSink

**Type:** Sink
**Status:** Stable

---

## Purpose
Writes an encoded DataFrame to a Kafka topic using Spark Structured Streaming's built-in Kafka sink.
Supports Avro, JSON, and raw bytes as the value column.

---

## Contract

```
Input:  DataFrame  (must contain column: value: binary  — and optionally: key: binary, headers: map)
Output: StreamingQuery (running query handle returned to PipelineRunner)
Config: sinks.kafka.*
```

---

## Behaviour

### Write Path
1. Reads `value` column (binary) — required
2. Reads `key` column (binary) — optional; if absent Kafka assigns null key
3. Reads `headers` column (map<string, binary>) — optional; passed through as Kafka headers
4. Writes to `sinks.kafka.output-topic` with configured producer settings

### Delivery Guarantee
- Exactly-once via Spark checkpointing + Kafka idempotent producer
- Requires `checkpoint-location` to be a durable path (HDFS or S3) — not local filesystem in production

### Trigger
Configured via `sinks.kafka.trigger` (default: `ProcessingTime("30 seconds")`).
Each sink in a pipeline runs as an independent streaming query with its own trigger.

### Retry
On transient Kafka write failure: Spark retries the micro-batch automatically (up to `spark.streaming.stopGracefullyOnShutdown` timeout).
On persistent failure: query stops, alert fires, pipeline must be restarted.

---

## Configuration Keys

```hocon
sinks.kafka {
  bootstrap-servers  = ${KAFKA_BOOTSTRAP_SERVERS}   # required
  output-topic       = "my-output-topic"             # required
  checkpoint-location = "s3://checkpoints/my-pipeline/kafka"  # required
  trigger            = "30 seconds"                  # optional, default 30s
  compression-type   = "snappy"                      # optional: none|gzip|snappy|lz4
  acks               = "all"                         # optional, default all
}
```

---

## Usage in Pipeline Spec (section 8)

```
| Implementation     | existing — KafkaSink         |
| Type               | Kafka                        |
| Target             | enriched-order-events        |
| Output Mode        | append                       |
| Trigger            | ProcessingTime("30 seconds") |
| Checkpoint Location| s3://checkpoints/orders/kafka|
```

---

## Constraints
- Output mode must be `append` — KafkaSink does not support `complete` or `update`
- `value` column must be `binary` type — encoder is responsible for serialization before sink receives the DataFrame
- Never use local filesystem for checkpoint in production (not shared across executors)

---

## Test Coverage Required
- Integration test: write 10 records → read back from embedded Kafka → assert count and value equality
- Header passthrough: assert headers present in output if set by encoder
