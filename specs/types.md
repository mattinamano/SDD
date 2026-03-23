# Domain Type Registry

> All shared case classes / schema types used across pipelines.
> Never redefine a type that exists here — import it from the shared types module.
> Add new types here before referencing them in a pipeline spec.

---

## Core Event Types

### `RawKafkaRecord`
```
key            : Array[Byte]   — Kafka message key (may be null)
value          : Array[Byte]   — Kafka message value (raw bytes)
topic          : String        — source topic name
partition      : Int           — Kafka partition
offset         : Long          — Kafka offset
timestamp      : Long          — Kafka message timestamp (epoch millis)
```

---

## Order Domain

### `OrderEvent`
Produced by: `AvroDecoder[OrderEvent]` from topic `raw-order-events`
```
orderId        : String        — UUID, never null
customerId     : String        — UUID, never null
eventType      : String        — CREATED | UPDATED | CANCELLED
amount         : Double        — order total, >= 0
currency       : String        — ISO 4217 (e.g. USD, EUR)
eventTimestamp : Long          — epoch millis
```

### `OrderEventWithCustomer`
Produced by: `CustomerMetadataEnricher`
Extends `OrderEvent` with:
```
customerTier   : String        — GOLD | SILVER | BRONZE | UNKNOWN
customerRegion : String        — e.g. EU, US-EAST, APAC, UNKNOWN
```

### `EnrichedOrderEvent`
Produced by: `GeoEnricher`
Extends `OrderEventWithCustomer` with:
```
continent      : String        — e.g. Europe, NorthAmerica
timezone       : String        — IANA tz (e.g. Europe/London)
eventDate      : String        — yyyy-MM-dd (derived from eventTimestamp)
eventHour      : Int           — 0-23 (derived from eventTimestamp, UTC)
```

---

## Customer Domain

### `CustomerMetadata`
Reference data. Loaded as broadcast variable from compacted topic `customer-metadata`.
```
customerId     : String        — UUID
tier           : String        — GOLD | SILVER | BRONZE
region         : String        — e.g. EU, US-EAST, APAC
updatedAt      : Long          — epoch millis of last update
```

---

## Error / Dead-Letter Types

### `DeadLetterRecord`
Written to DLQ by `KafkaDlqPublisher` or `S3DlqWriter`.
```
originalTopic  : String        — source topic
originalOffset : Long          — source offset
originalPartition : Int
rawValue       : Array[Byte]   — original unparseable bytes
errorMessage   : String        — exception message
errorClass     : String        — exception class name
failedAt       : Long          — epoch millis
pipelineId     : String        — pipeline.* identifier
```

---

## Naming Conventions
- Input types from decoders: noun + `Event` (e.g. `OrderEvent`, `PaymentEvent`)
- Intermediate types after enrichment: base type + `With<EnricherName>` suffix
- Final output types: `Enriched` prefix (e.g. `EnrichedOrderEvent`)
- Reference/lookup types: noun + `Metadata` or `Ref` (e.g. `CustomerMetadata`)
