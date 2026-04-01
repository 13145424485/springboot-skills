# Architecture Patterns

## Target Style
Use an enterprise Spring Boot monolith or modular monolith organized around business domains, not around generic technical layers.

## Core Boundaries
- Domain-first packages are the default.
- Controllers stay thin and handle transport concerns only.
- Services own business orchestration and cross-component coordination.
- Mappers own persistence access only.
- Add `event`, `outbox`, and `integration` only when a domain needs them.

## Boundary Rules
- Keep domain logic out of controllers, mappers, and shared utility buckets.
- Keep read models separate from write models when the use case benefits from it.
- Keep infrastructure clients behind explicit domain-local services or adapters.
- Avoid controller-to-controller, mapper-to-mapper, or domain-to-domain coupling without a service boundary.

## Read / Write Shape
- Treat the primary database as the source of truth for writes.
- Use Redis, Elasticsearch, projections, and feed tables as read-optimized collaborators.
- Accept eventual consistency for async projections, search indexing, and cache rebuilds.

## When to Add Event or Outbox Layers
- Cross-domain updates need reliable handoff.
- A write must trigger async aggregation or downstream synchronization.
- Search, cache, or external-system updates must be decoupled from the primary transaction.
- Recovery, retry, or replay behavior needs to be explicit.
