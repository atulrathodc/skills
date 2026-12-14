---
name: openapi-specification
description: Author, validate, and keep OpenAPI 3.1 specifications aligned with backend routes, schemas, and error responses.
triggers: [openapi, swagger, api spec, api schema]
aliases: [openapi, swagger]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# OpenAPI 3.1 Specification Engineering

Keep OpenAPI specs accurate, modular, and strictly synchronized with real route handlers.

## Workflow

1. **Discover actual routes & models**: Inspect router registrations, request validators, response serializers, and auth middleware before editing the spec.
2. **Design clean schemas**:
   - Define reusable domain objects, pagination envelopes, and standard error shapes (`application/problem+json` / RFC 9457) under `components/schemas`.
   - Give every operation a unique, camelCase `operationId`, clear `summary`, `tags`, and explicit `security` requirements.
   - Document all realistic status codes (`200/201/204`, `400`, `401`, `403`, `404`, `409`, `422`, `429`, `500`) — never only `200`.
   - Include concrete `example` / `examples` payloads that match schema constraints (`format`, `minimum`, `enum`, `required`).
3. **Validate**: Run the repo's spec linter/validator (e.g., Redocly, Spectral, or schema test) and verify generated clients/types compile cleanly.
