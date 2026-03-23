# Pipeline SDD Template

> Copy to `specs/pipelines/<pipeline-name>.md` for each new pipeline.
> All sections are required before implementation begins.

---

## 1. Identity

| Field | Value |
|-------|-------|
| Pipeline Name | |
| Pipeline ID | `pipeline.<domain>.<name>` |
| Owner | |
| Status | Draft / Approved / Deprecated |
| SLA | e.g. < 30s end-to-end latency |

---

## 2. Purpose
<!-- One paragraph: what problem does this pipeline solve? -->

---

## 3. Data Flow

```
[Kafka Topic: <input-topic>]
        │
        ▼
[Consumer: <ConsumerImpl>]
        │  raw bytes
        ▼
[Decoder: <DecoderImpl>]
        │  Dataset[<InputType>]
        ▼
[Enricher 1: <EnricherImpl1>]
        │  Dataset[<TypeAfterEnricher1>]
        ▼
[Enricher N: <EnricherImplN>]
        │  Dataset[<OutputType>]
        ▼
[Encoder: <EncoderImpl>]
        │  serialized
        ▼
[Sink 1: <SinkImpl1>]  →  <target>
[Sink N: <SinkImplN>]  →  <target>
```

---

## 4. Consumer

| Field | Value |
|-------|-------|
| Input Topic | |
| Consumer Group | |
| Starting Offset | earliest / latest |
| Max Offsets Per Trigger | |

---

## 5. Decoder

| Field | Value |
|-------|-------|
| Implementation | (existing / new) |
| Input Format | Avro / JSON / Protobuf |
| Schema / Subject | |
| Output Type | `<CaseClassName>` |
| Error Handling | dead-letter / skip / fail-fast |

### Output Schema
```
FieldName : Type  — description
FieldName : Type  — description
```

---

## 6. Enrichers

> List in execution order. Each enricher must be pure (no I/O, no side effects).

### Enricher 1 — `<Name>`
| Field | Value |
|-------|-------|
| Implementation | (existing / new) |
| Input Type | |
| Output Type | |
| Purpose | |
| Reference Data | None / broadcast variable / config |

**Transformation Rules:**
<!-- Precise enough to implement without ambiguity -->

### Enricher N — `<Name>`
<!-- Repeat block -->

---

## 7. Encoder

| Field | Value |
|-------|-------|
| Implementation | (existing / new) |
| Output Format | Avro / JSON / Protobuf / Parquet |
| Schema / Subject | |
| Compression | None / Snappy / GZIP |

---

## 8. Sinks

### Sink 1 — `<Name>`
| Field | Value |
|-------|-------|
| Implementation | (existing / new) |
| Type | Kafka / S3 / JDBC / Console |
| Target | topic / path / table |
| Output Mode | append / update / complete |
| Trigger | e.g. ProcessingTime("30 seconds") |
| Checkpoint Location | |

### Sink N — `<Name>`
<!-- Repeat block -->

---

## 9. Configuration

```hocon
pipeline.<name> {
  kafka {
    bootstrap-servers = ${KAFKA_BOOTSTRAP_SERVERS}
    input-topic       = ""
    consumer-group    = ""
    max-offsets       = 100000
  }
  decoder {
    # decoder-specific keys
  }
  enrichers {
    # enricher-specific keys
  }
  sinks {
    # sink-specific keys + checkpoint locations
  }
}
```

---

## 10. Error Handling

| Scenario | Behavior | Dead-Letter Target |
|----------|----------|--------------------|
| Decoder parse failure | | |
| Enricher exception | | |
| Sink write failure | | |

---

## 11. Test Plan

- [ ] Decoder: round-trip test
- [ ] Enricher N: unit test with edge cases listed here
- [ ] Encoder: output schema validation
- [ ] Integration: full pipeline with embedded Kafka, assert sink output
- [ ] Dead-letter: inject malformed record, assert DLQ receives it

---

## 12. Open Questions

| # | Question | Decision | Date |
|---|----------|----------|------|
| 1 | | | |

---

## 13. Change Log

| Date | Author | Change |
|------|--------|--------|
| | | Initial draft |
