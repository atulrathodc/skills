---
name: domain-driven-design
description: Master guide for Domain-Driven Design (DDD), Clean Architecture, and Hexagonal (Ports & Adapters) architecture — pure domain core, inside-out decomposition, dependency inversion, and multi-ecosystem patterns.
aliases: [ddd, clean-architecture, hexagonal]
triggers: [ddd, domain-driven, domain driven, aggregate, aggregate root, value object, bounded context, hexagonal, clean architecture, onion architecture, ports and adapters, cqrs, event sourcing, domain event, domain service]
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
---

# Domain-Driven Design (DDD) & Clean / Hexagonal Architecture

Domain-Driven Design places the core business domain and ubiquitous language at the center of software engineering.

## 1. Golden Rules & Dependency Inversion

1. **Inward Dependencies Only**: High-level domain logic never imports frameworks, ORMs, databases, or HTTP layers.
   - `Presentation (Primary Adapters) -> Application -> Domain Core`
   - `Infrastructure (Secondary Adapters) -> [Implements Domain Ports] -> Domain Core`
2. **Pure Domain Core**: Zero framework or persistence annotations on domain entities/aggregates/value objects.
3. **Aggregates Enforce Invariants**: External code references only the Aggregate Root, and cross-aggregate references use Identity only (`customerId`, never `customer`).
4. **Immutable Value Objects**: Self-validate on construction and compare by value.
5. **Domain Events**: Past-tense business facts (`OrderPlaced`, `SubscriptionCancelled`) driving eventual consistency across bounded contexts.

## 2. Inside-Out Task Decomposition Order

When planning or implementing a DDD / Clean / Hexagonal system, decompose strictly inside-out:

1. **Domain Core**: Pure entities, aggregates, value objects, domain events, and business invariants with zero framework/DB dependencies.
2. **Domain Contracts & Ports**: Repository interfaces, domain service interfaces, and event publisher ports in the domain layer.
3. **Application Layer**: Use cases, command/query handlers, application services, DTOs, and mappers (orchestration only — no business rules).
4. **Infrastructure Adapters**: Repository implementations, ORM/database entities, persistence mappers, external clients, and messaging adapters.
5. **Presentation / API**: Controllers, route handlers, CLI commands, request validation, and serializers.
6. **Verification**: Pure in-memory domain unit tests (0 mocks) first, then application use-case tests, repository integration tests, and API smoke checks.

## 3. Canonical Layer Layout

```
<project-root>/
├── domain/          # Pure entities, aggregates, value objects, events, ports, domain services
├── application/     # Use cases, commands/queries, DTOs, mappers
├── infrastructure/  # Persistence/ORM adapters, external API clients, event publishers
└── presentation/    # REST/GraphQL/CLI driving adapters and middleware
```

## 4. Ecosystem Conventions

- **TypeScript/Node**: Frozen Value Objects, pure classes/types in `domain/`, repository interfaces in `domain/ports/`, Prisma/TypeORM/SQL adapters in `infrastructure/`.
- **Java/Spring Boot**: Pure Java records/classes in `domain/` (no `@Entity` or Spring imports); `@Service`/`@Transactional` in `application/`; Spring Data JPA + mappers in `infrastructure/`; `@RestController` in `presentation/`.
- **Go**: `package domain` structs + interfaces; `package application` use cases; `package infrastructure` SQL/pgx adapters; `package presentation` HTTP handlers.
- **Python**: `@dataclass(frozen=True)` Value Objects; pure domain classes; SQLAlchemy adapters in `infrastructure/`; FastAPI routers + Pydantic schemas in `presentation/`.
