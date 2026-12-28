---
name: api-contract-intelligence
description: Audit OpenAPI/Swagger specifications for backward-incompatible breaking changes and detect Express, NestJS, Fastify, or Spring Boot routes drifting from API contracts (/api).
aliases: [openapi-drift, contract-compatibility]
triggers: [/api, openapi breaking change, swagger drift, route drift, backward compatibility]
allowed-tools: Read, Grep, Glob, Bash
argument-hint: "[base-spec] [target-spec]"
paths: ["openapi.*", "swagger.*", "api/**", "docs/openapi.*"]
---

# API Contract Compatibility & Route Drift Playbook (`/api`)

## 1. Spec Discovery Order (`ApiContractEngine`)
Check `openapi.json`, `openapi.yaml`, `openapi.yml`, `swagger.json`, `swagger.yaml`, `api/openapi.*`, and `docs/openapi.*`.

## 2. Five Breaking-Change Rules & Remediations (`ContractCompatibilityValidator`)
1. **`ENDPOINT_REMOVED` (`CRITICAL`)**: Keep endpoint alive with `@deprecated` or version under `/v2/`.
2. **`REQUIRED_REQUEST_FIELD_ADDED` (`HIGH`)**: Make new request fields optional with sensible server-side defaults.
3. **`PARAMETER_MADE_REQUIRED` (`HIGH`)**: Preserve optionality for existing clients.
4. **`RESPONSE_FIELD_REMOVED` (`HIGH`)**: Keep field populated (or nullable/deprecated) across deprecation window.
5. **`HTTP_STATUS_REMOVED` (`MEDIUM`)**: Preserve documented status codes expected by callers.

## 3. Code-to-Spec Route Drift & Known Parser Caveats
- Normalizes Express/Nest/Fastify `:param` and Spring `@GetMapping("/{param}")` paths to `{param}` to flag undocumented routes or unimplemented spec endpoints.
- **Practitioner Caveat**: `OpenApiParser`'s lightweight YAML fallback only extracts path/method headers — convert YAML specs to JSON (or parse with full `yaml` package) when auditing nested request/response property schemas, and inspect FastAPI/Flask/Go routers directly with `Grep`.
