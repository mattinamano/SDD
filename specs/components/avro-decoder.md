# Component Spec — AvroDecoder[A]

**Type:** Decoder
**Status:** Stable — do not change contract without a new ADR

---

## Purpose
Deserializes Confluent-compatible Avro bytes from a Kafka value column into a typed Spark Dataset.
Handles schema evolution via Schema Registry subject lookup.

---

## Contract

```
Input:  DataFrame  (columns: key: binary, value: binary, ...Kafka metadata)
Output: Dataset[A] (A must have an implicit Spark Encoder and Avro schema derivable via reflection)
Config: decoder.subject, decoder.schema-registry-url, decoder.error-strategy
```

---

## Behaviour

### Happy Path
1. Strips the 5-byte Confluent magic header from `value`
2. Looks up writer schema by schema ID from Schema Registry
3. Deserializes bytes using writer schema, projects to reader schema (derived from `A`)
4. Returns `Dataset[A]`

### Error Handling (see ADR-002)
Controlled by `decoder.error-strategy`:

| Strategy | Behaviour |
|----------|-----------|
| `dead-letter` | Serialize failed record as `DeadLetterRecord`, publish to `decoder.dlq-topic` via `KafkaDlqPublisher` |
| `skip` | Drop record, increment `pipeline.decoder.skip_count` metric |
| `fail-fast` | Rethrow exception — crashes streaming query |

Default: `dead-letter`

### Schema Evolution
- Backward-compatible schema changes (added nullable fields): handled automatically
- Breaking changes: decoder will DLQ or fail depending on error strategy
- Forward compatibility: not guaranteed — decoder uses reader schema from `A` definition

---

## Configuration Keys

```hocon
decoder {
  schema-registry-url = ${SCHEMA_REGISTRY_URL}   # required
  subject             = "my-topic-value"           # required
  error-strategy      = "dead-letter"              # dead-letter | skip | fail-fast
  dlq-topic           = "my-topic-dlq"             # required if error-strategy = dead-letter
}
```

---

## Usage in Pipeline Spec (section 5)

```
| Implementation | existing — AvroDecoder          |
| Input Format   | Avro                            |
| Schema/Subject | my-topic-value (Schema Registry)|
| Output Type    | MyEvent                         |
| Error Handling | dead-letter → my-topic-dlq      |
```

---

## Test Coverage Required
- Round-trip: serialize `MyEvent` to Avro → decode → assert field equality
- Schema evolution: decode with a schema that has an extra nullable field added
- Corrupt bytes: pass `Array[Byte](0,1,2)` → assert record appears in DLQ, stream continues
