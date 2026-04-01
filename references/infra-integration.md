# Infrastructure Integration

## Redis
- Use Redis for cache, verification codes, counters, locks, and rate limiting.
- Centralize key naming in helper or schema classes.
- Keep TTL, serialization, and key prefixes explicit.

## Kafka And Outbox
- Use Kafka or similar messaging for async aggregation, decoupling, and downstream propagation.
- Define event payloads explicitly and keep them stable.
- Plan for retry, idempotency, ordering, and replay.
- If a domain uses an outbox relay, keep relay code, topic names, and consumer groups next to the messaging integration.

## Elasticsearch
- Use Elasticsearch for keyword search, ranking, and read-side queries.
- Keep the primary store authoritative.
- Treat indexing as a derived concern, not as the source of truth.

## OSS
- Wrap object storage behind dedicated storage services or adapters.
- Centralize bucket, object-key, and metadata conventions.
- Keep upload and download semantics clear at the service boundary.

## LLM / RAG
- Isolate model or retrieval logic behind capability-specific services.
- Keep prompts, retrieval rules, and model selection out of unrelated domains.
- Treat model integration as optional and degradable.
