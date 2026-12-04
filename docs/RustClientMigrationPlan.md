# Migration plan: Confluent.Kafka 2.x to the Rust-core client

## Goal

Move the extension from Confluent.Kafka 2.x (librdkafka) to Confluent.Kafka 4.x, the .NET client built on the Rust core in [confluentinc/kafka-clients](https://github.com/confluentinc/kafka-clients). Existing users, the extension bundle, and the Scale Controller must keep working during the move.

This is a plan for later. Confluent.Kafka 4.x is in preview today (4.4.0-beta.1).

## Approach

Ship the new client as a new major version of the same packages. Users pick the old or the new extension per app. A single build never contains both.

| Package | Old | New |
|---|---|---|
| `Microsoft.Azure.WebJobs.Extensions.Kafka` | 4.x, Confluent.Kafka 2.x | 5.x, Confluent.Kafka 4.x |
| `Microsoft.Azure.Functions.Worker.Extensions.Kafka` | 4.x, points at WebJobs 4.x | 5.x, points at WebJobs 5.x |

The binding name stays `kafkaTrigger`. After all users move, the 4.x line is deleted.

A new package ID does not let both versions live in one build. Confluent.Kafka 2.x and 4.x share the same package ID and assembly name, so a project that references both fails with `NU1605`. Both extensions would also register `kafkaTrigger`.

## Rollout order

.NET isolated apps go first. They do not use the extension bundle. `Worker.Extensions.Kafka.csproj` pins the WebJobs extension version with `<WebJobsExtension>`, so each app chooses 4.x or 5.x. Apps that use the bundle (Java, Python, Node.js, and PowerShell) wait for a bundle major version.

1. **Isolated preview.** Publish WebJobs 5.0.0-preview and Worker 5.0.0-preview. The bundle and the Scale Controller do not change.
2. **Isolated GA.** Release 5.x. The 4.x line gets security fixes only.
3. **Bundle.** Add 5.x to the next bundle major version, on the bundle team's schedule. The current bundle major keeps 4.x.
4. **Scale Controller switch.** After the 4.x bundle reaches end of life, change the Scale Controller reference from 4.x to 5.x.
5. **Delete 4.x.**

The Scale Controller changes once, in step 4.

## Why one Scale Controller version scales both

The Scale Controller references one Kafka extension version (`SharedReferences.props`) and dispatches by the `kafkaTrigger` type string. The scaler reads committed offsets and watermarks from the broker, so it does not depend on the client that the app uses.

Tests against Apache Kafka 4.1 confirmed this. The test topic had 100 messages and 40 committed, so the expected lag is 60.

- `KafkaMetricsProvider` from extension 4.3.2 read a lag of 60 from a group that a Confluent.Kafka 4.x consumer used with `group.protocol=consumer` (KIP-848).
- The Confluent.Kafka 4.x admin API read a lag of 60 from a group that a Confluent.Kafka 2.x consumer used with the classic protocol.
- A Confluent.Kafka 4.x consumer resumed from the offsets that a 2.x classic consumer committed. An app can move to 5.x without a new consumer group.
- A Confluent.Kafka 2.x consumer and a 4.x consumer joined the same group at the same time without errors.

## Rules for 5.x

- Keep the trigger attribute property names and meanings. Only add properties. The Scale Controller reads `function.json` metadata with the `KafkaMetaData` type of the version that it references.
- Keep the `KafkaRecordProto` format between the worker and the extension.
- Fail at startup with a clear error for settings that 4.x does not support.
- Remove Confluent types from the public API, such as `AutoOffsetReset`, `SaslMechanism`, and `ISchemaRegistryClient`.

## Gaps in Confluent.Kafka 4.x today

These gaps decide when steps 2 and 4 can happen.

- SASL supports only PLAIN. OAUTHBEARER and SCRAM throw at construction. Until they work, a 5.x Scale Controller cannot scale extension 4.x apps that use them.
- Only `group.protocol=consumer` (KIP-848) works. Event Hubs support for KIP-848 is not yet confirmed.
- There are no Schema Registry serializers for Avro and Protobuf.
- There are no native binaries for musl (Alpine), Windows arm64, or macOS x64.
- The client has no error, log, or statistics callbacks.

## Open questions

- Does Event Hubs support KIP-848, mixed groups, and the offset handoff above?
- Does the Functions host conflict with the `Microsoft.Bcl.AsyncInterfaces` 10.0 dependency of Confluent.Kafka 4.x?
- Does Confluent.Kafka 4.x ignore librdkafka-only settings, such as `queued.min.messages`?
