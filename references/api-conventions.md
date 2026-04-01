# API Conventions

## DTO Rules
- Prefer `record` for request and response models.
- Validate request DTOs with Jakarta Validation.
- Never expose persistence entities directly to clients.
- Use dedicated read models such as projections or feed rows when a query shape is different from the write model.

## Controller Rules
- Keep controllers focused on request parsing, service calls, and HTTP mapping.
- Return DTOs directly for simple `200 OK` reads.
- Use `ResponseEntity` when status, headers, or empty responses matter.

## HTTP Semantics
- `200 OK`: successful read or update with a response body.
- `201 Created`: resource creation with a representation or `Location` header.
- `204 No Content`: successful command with no response body.
- `400 Bad Request`: validation failure or malformed input.
- `401 Unauthorized`: missing or invalid authentication.
- `403 Forbidden`: authenticated but not authorized.
- `404 Not Found`: resource does not exist.
- `409 Conflict`: state conflict, duplicate action, or idempotency collision.
- `500 Internal Server Error`: unexpected server-side failure.

## Pagination And Reads
- Use page/size for straightforward page browsing.
- Use cursor, search-after, or similar patterns for deep lists and relevance-driven reads.
- Make response ordering explicit when the client depends on stable ordering.
