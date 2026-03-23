# Component Catalog

> Single source of truth for all existing pipeline components.
> Before implementing anything new, check here first.
> Update this file whenever a new reusable component is added.

---

## Consumers

| Class | Topic Pattern | Config Prefix | Notes |
|-------|--------------|---------------|-------|
| `KafkaByteConsumer` | any | `pipeline.*.kafka` | General-purpose; reads key+value as raw bytes |
| `KafkaAvroConsumer` | any | `pipeline.*.kafka` | Deserializes key with schema registry; value still bytes |

---

## Decoders

| Class | Format | Input | Output Type | Error Handling |
|-------|--------|-------|-------------|----------------|
| `AvroDecoder[A]` | Avro | raw bytes + schema registry | `Dataset[A]` | DLQ topic (configurable) |
| `JsonDecoder[A]` | JSON | raw bytes | `Dataset[A]` | skip + log |
| `ProtobufDecoder[A]` | Protobuf | raw bytes | `Dataset[A]` | DLQ topic (configurable) |

**Usage note:** Pass the target case class as type param. Schema/subject resolved via config key `decoder.subject`.

---

## Enrichers

| Class | Input Type | Output Type | Purpose | External Dependency |
|-------|-----------|-------------|---------|---------------------|
| `GeoEnricher` | any with `customerRegion: String` | adds `continent`, `timezone` | Region → geo mapping | static config file |
| `CustomerMetadataEnricher` | any with `customerId: String` | adds `customerTier`, `customerRegion` | Broadcast join on customer reference data | compacted Kafka topic (broadcast at startup) |
| `EventTimestampEnricher` | any with `eventTimestamp: Long` | adds `eventDate`, `eventHour` | Derives partition-friendly date fields | none |
| `NullSafetyEnricher[A]` | `Dataset[A]` | `Dataset[A]` | Replaces nulls with domain defaults | config defaults |

---

## Encoders

| Class | Output Format | Compression | Config Prefix | Notes |
|-------|--------------|-------------|---------------|-------|
| `AvroEncoder[A]` | Avro | Snappy (default) | `encoder.subject` | Registers schema if not present |
| `JsonEncoder[A]` | JSON | None | — | Useful for debug sinks |
| `ParquetEncoder[A]` | Parquet | Snappy | `encoder.partition-by` | Supports partition column config |

---

## Sinks

| Class | Target | Output Mode | Config Prefix | Notes |
|-------|--------|-------------|---------------|-------|
| `KafkaSink` | Kafka topic | append | `sinks.kafka` | Supports headers passthrough |
| `S3ParquetSink` | S3 path | append | `sinks.s3` | Partitions by date/hour if encoder adds those fields |
| `JdbcSink` | PostgreSQL / MySQL | append / update | `sinks.jdbc` | Upsert supported via `upsert-key` config |
| `ConsoleSink` | stdout | append | — | Dev/test only — never use in production |

---

## Dead-Letter Components

| Class | Purpose | Config Prefix |
|-------|---------|---------------|
| `KafkaDlqPublisher` | Writes unparseable records + error metadata to DLQ topic | `dlq.kafka` |
| `S3DlqWriter` | Writes failed records to S3 for manual inspection | `dlq.s3` |
