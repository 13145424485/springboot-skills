# Package Layout

## Top-Level Domains
Prefer one package per business capability. Typical domains in this style include `auth`, `user`, `order`, `billing`, `catalog`, `search`, `storage`, plus `common` and `config` for shared concerns.

## Domain Template
```text
com.example.<domain>
  api
    dto
  service
    impl
  mapper
  model
  config
  event
  outbox
  integration
```

## Responsibilities
- `api`: HTTP endpoints and DTOs.
- `service`: use-case orchestration.
- `mapper`: persistence access.
- `model`: domain-local persistence and query types, split into explicit subpackages when a domain needs distinct entity, row, projection, or view shapes.
- `config`: domain-local Spring configuration.
- `event`: local events, listeners, and message payloads.
- `outbox`: durable event handoff and relay support.
- `integration`: external service adapters and client wrappers.

## Shared Code Rules
- Put only cross-domain concerns in `common`.
- Keep `config` free of business rules.
- Do not use package names as a dumping ground for generic helpers.
- If a package cannot explain its own responsibility in one sentence, split it.
