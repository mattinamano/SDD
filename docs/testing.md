# Testing Conventions

---

## Framework & Libraries

| Purpose | Library |
|---------|---------|
| Unit tests | ScalaTest (`AnyFlatSpec` + `Matchers`) |
| Spark tests | `spark-testing-base` (`DatasetSuiteBase`) |
| Kafka integration | `embedded-kafka` |
| Schema registry | `schema-registry-mock` |
| Mocking | ScalaMock (only for external HTTP calls — never for Spark or Kafka) |

---

## Test Directory Layout

```
src/test/scala/pipeline/
  unit/
    decoders/         — one file per decoder
    enrichers/        — one file per enricher
    encoders/         — one file per encoder
  integration/
    <PipelineName>IntegrationSpec.scala   — one per pipeline
  fixtures/
    TestData.scala    — shared sample records
    SparkTestSession.scala
```

---

## Unit Test Rules

### Enrichers
- Extend `DatasetSuiteBase` (provides `spark` implicitly)
- Test each enricher in complete isolation — no consumer, decoder, or sink involved
- Required test cases for every enricher:
  - Happy path with representative input
  - Edge case: null / missing optional fields
  - Edge case: unknown reference data (e.g. unknown customerId)
  - Boundary values (empty strings, zero amounts, max timestamps)

```scala
class CustomerMetadataEnricherSpec extends AnyFlatSpec
    with DatasetSuiteBase with Matchers {

  "CustomerMetadataEnricher" should "enrich known customer with correct tier" in {
    val input = Seq(OrderEvent("ord-1", "cust-known", "CREATED", 99.0, "USD", 0L))
    val result = enricher.enrich(spark.createDataset(input))
    result.first().customerTier shouldBe "GOLD"
  }

  it should "use UNKNOWN tier for unrecognised customer ID" in { ... }
}
```

### Decoders
- Must test round-trip: encode a record → decode → assert all fields identical
- Must test corrupt input: pass random bytes → assert record lands in DLQ, not thrown exception

### Encoders
- Assert output DataFrame schema exactly matches expected (field names, types, nullability)
- Assert no data loss: row count in == row count out

---

## Integration Test Rules

- One `IntegrationSpec` per pipeline, placed in `integration/`
- Uses `EmbeddedKafka` — never connects to real brokers
- Pattern:

```
1. Start embedded Kafka
2. Publish N test records to input topic
3. Run pipeline with trigger Once
4. Read output topic / sink output
5. Assert record count and key field values
6. Assert DLQ is empty (happy path) or has expected count (error path)
```

- Checkpoint dirs use a temp directory (`Files.createTempDirectory`)
- Each test gets a unique consumer group to avoid offset conflicts

---

## What NOT to Mock
- Spark DataFrames / Datasets — always use real `SparkSession` (local mode)
- Kafka producer/consumer — always use `EmbeddedKafka`
- Schema registry — always use `SchemaRegistryMock`

Only mock: external HTTP enrichment APIs (if any).

---

## Running Tests

```bash
# Unit tests only (fast)
sbt testOnly pipeline.unit.*

# Integration tests
sbt testOnly pipeline.integration.*

# All tests
sbt test
```

---

## Coverage Requirement
- Enrichers: 100% branch coverage (pure functions, no excuse)
- Decoders/Encoders: happy path + corrupt input minimum
- Integration: at least one test per pipeline covering full happy path
