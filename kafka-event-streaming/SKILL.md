---
name: kafka-event-streaming
description: Design reliable Kafka/Redpanda producers, consumers, partitioning, dead-letter topics, and schema evolution.
triggers: [kafka, redpanda, event streaming, consumer group, dead letter topic]
aliases: [kafka, redpanda]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# Kafka / Redpanda Event Streaming

Build fault-tolerant event pipelines with clear ordering guarantees and safe reprocessing.

## Design Guidelines

- **Partitioning & ordering**: Choose a partition key that preserves per-entity order (e.g., `orderId`, `tenantId`) without creating hot partitions. Never assume global ordering across partitions.
- **Producers**:
  - Enable idempotent delivery (`enable.idempotence=true`, `acks=all`) and configure bounded retries with backoff.
  - Include `eventId`, `eventType`, `schemaVersion`, `occurredAt`, and `traceId` in headers or envelope.
- **Consumers**:
  - Make every consumer handler **idempotent** (at-least-once delivery is the norm; deduplicate via `eventId` or upsert semantics).
  - Commit offsets *after* durable processing, never before.
  - Distinguish transient errors (retry with backoff) from poison pills (route to a Dead-Letter Topic with original headers + error reason so partitions don't stall).
- **Schema evolution**: Enforce backward/forward compatibility (additive optional fields; never rename or change types of existing fields in place).
