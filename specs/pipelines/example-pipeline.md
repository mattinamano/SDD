# Pipeline SDD — Example Pipeline
> Reference spec. Shows a filled-out template for a simple order-events pipeline.

## 1. Identity

| Field | Value |
|-------|-------|
| Pipeline Name | Order Events Enrichment |
| Pipeline ID | `pipeline.orders.enrichment` |
| Owner | Data Platform Team |
| Status | Approved |
| SLA | < 20s end-to-end |

## 2. Purpose
Consumes raw order events from Kafka, enriches with customer metadata and geo data, then publishes enriched events to a downstream Kafka topic and writes to S3 for analytics.

## 3. Data Flow

```
[Kafka Topic: raw-order-events]
        │
        ▼
[Consumer: KafkaByteConsumer]
        │  raw bytes
        ▼
[Decoder: AvroDecoder[OrderEvent]]
        │  Dataset[OrderEvent]
        ▼
[Enricher 1: CustomerMetadataEnricher]
        │  Dataset[OrderEventWithCustomer]
        ▼
[Enricher 2: GeoEnricher]
        │  Dataset[EnrichedOrderEvent]
        ▼
[Encoder: AvroEncoder[EnrichedOrderEvent]]
        │  serialized Avro bytes
        ▼
[Sink 1: KafkaSink]       →  enriched-order-events (Kafka)
[Sink 2: S3ParquetSink]   →  s3://datalake/orders/enriched/
```

## 4. Consumer
| Field | Value |
|-------|-------|
| Input Topic | `raw-order-events` |
| Consumer Group | `order-enrichment-cg` |
| Starting Offset | latest |
| Max Offsets Per Trigger | 50000 |

## 5. Decoder
| Field | Value |
|-------|-------|
| Implementation | existing — `AvroDecoder` |
| Input Format | Avro |
| Schema / Subject | `raw-order-events-value` (Schema Registry) |
| Output Type | `OrderEvent` |
| Error Handling | dead-letter to `raw-order-events-dlq` |

### Output Schema
```
orderId       : String   — unique order identifier
customerId    : String   — customer UUID
eventType     : String   — CREATED / UPDATED / CANCELLED
amount        : Double   — order total
currency      : String   — ISO 4217
eventTimestamp: Long     — epoch millis
```

## 6. Enrichers

### Enricher 1 — `CustomerMetadataEnricher`
| Field | Value |
|-------|-------|
| Implementation | new |
| Input Type | `OrderEvent` |
| Output Type | `OrderEventWithCustomer` |
| Purpose | Joins customer tier and region from broadcast reference table |
| Reference Data | broadcast variable loaded from `customer-metadata` Kafka compacted topic at startup |

**Transformation Rules:**
- Join `customerId` → `{customerTier: String, customerRegion: String}`
- If no match: `customerTier = "UNKNOWN"`, `customerRegion = "UNKNOWN"` (never drop the record)

### Enricher 2 — `GeoEnricher`
| Field | Value |
|-------|-------|
| Implementation | existing |
| Input Type | `OrderEventWithCustomer` |
| Output Type | `EnrichedOrderEvent` |
| Purpose | Maps `customerRegion` → `{continent, timezone}` from config file |
| Reference Data | static map in `geo-mapping.conf` |

## 7. Encoder
| Field | Value |
|-------|-------|
| Implementation | existing — `AvroEncoder` |
| Output Format | Avro |
| Schema / Subject | `enriched-order-events-value` |
| Compression | Snappy |

## 8. Sinks

### Sink 1 — `KafkaSink`
| Field | Value |
|-------|-------|
| Implementation | existing |
| Type | Kafka |
| Target | `enriched-order-events` |
| Output Mode | append |
| Trigger | ProcessingTime("15 seconds") |
| Checkpoint Location | `s3://checkpoints/order-enrichment/kafka` |

### Sink 2 — `S3ParquetSink`
| Field | Value |
|-------|-------|
| Implementation | existing |
| Type | S3 |
| Target | `s3://datalake/orders/enriched/` |
| Output Mode | append |
| Trigger | ProcessingTime("5 minutes") |
| Checkpoint Location | `s3://checkpoints/order-enrichment/s3` |

## 9. Configuration

```hocon
pipeline.orders.enrichment {
  kafka {
    bootstrap-servers = ${KAFKA_BOOTSTRAP_SERVERS}
    input-topic       = "raw-order-events"
    consumer-group    = "order-enrichment-cg"
    max-offsets       = 50000
  }
  decoder {
    schema-registry-url = ${SCHEMA_REGISTRY_URL}
    subject             = "raw-order-events-value"
    dlq-topic           = "raw-order-events-dlq"
  }
  enrichers {
    customer-metadata-topic = "customer-metadata"
    geo-mapping-file        = "geo-mapping.conf"
  }
  sinks {
    kafka-output-topic     = "enriched-order-events"
    s3-path                = "s3://datalake/orders/enriched/"
    kafka-checkpoint       = "s3://checkpoints/order-enrichment/kafka"
    s3-checkpoint          = "s3://checkpoints/order-enrichment/s3"
  }
}
```

## 10. Error Handling

| Scenario | Behavior | Dead-Letter Target |
|----------|----------|--------------------|
| Decoder parse failure | skip + DLQ | `raw-order-events-dlq` |
| Enricher exception | fail-fast (restart query) | — |
| Kafka sink failure | retry 3x, then fail | — |
| S3 sink failure | retry 3x, then fail | — |

## 11. Test Plan

- [ ] Decoder: Avro round-trip, assert all fields preserved
- [ ] CustomerMetadataEnricher: known customer ID returns correct tier; unknown ID returns UNKNOWN
- [ ] GeoEnricher: all regions in geo-mapping.conf covered; unmapped region test
- [ ] Encoder: output Avro matches enriched-order-events schema exactly
- [ ] Integration: publish 10 orders to embedded Kafka, assert 10 records in Kafka sink output
- [ ] Dead-letter: publish corrupt Avro bytes, assert 1 record in DLQ topic

## 12. Open Questions

| # | Question | Decision | Date |
|---|----------|----------|------|
| 1 | Should UNKNOWN customers be filtered out rather than enriched with defaults? | Keep with UNKNOWN — downstream filters | 2026-03-01 |

## 13. Change Log

| Date | Author | Change |
|------|--------|--------|
| 2026-03-01 | Data Platform | Initial draft |
| 2026-03-10 | Data Platform | Added S3 sink, approved |
