---
name: database-query-and-migration-safety
description: Audit SQL/ORM queries for N+1 loops, SELECT *, missing LIMIT, and missing composite indexes, and validate zero-downtime Expand-Contract DDL migrations (/database).
aliases: [db-safety, sql-migration-audit]
triggers: [/database, N+1 query, zero downtime migration, locking alter, CREATE INDEX CONCURRENTLY]
allowed-tools: Read, Grep, Glob, Bash
argument-hint: "[scan|migrations]"
paths: ["**/*.sql", "**/migrations/**", "**/migrate/**", "**/flyway/**", "**/liquibase/**"]
---

# Database Query Optimization & Zero-Downtime Migration Safety (`/database`)

## 1. Query & Index Audit (`QueryAnalyzer` & `IndexAdvisor`)
- **`DB-N-PLUS-ONE` (`CRITICAL`)**: Never execute `find`/`query`/`execute` inside `for`/`while`/`.map()` loops — batch with `WHERE id IN (...)`, `JOIN`, or DataLoader/eager fetching.
- **`DB-SELECT-STAR` (`MEDIUM`)** & **`DB-MISSING-LIMIT` (`LOW`)**: Project explicit columns and bound list queries with pagination (`LIMIT` / cursor).
- **Composite Index Rule**: Order equality predicates (`=`) before range/sort columns (`>`, `<`, `ORDER BY`).

## 2. Zero-Downtime DDL Rules (`MigrationSafetyValidator`)
- **`DROP_TABLE` / `DROP_COLUMN` (`CRITICAL`)**: Use **Expand-Contract** (stop reading/writing column in app deploy N -> drop column in deploy N+1).
- **`LOCKING_ALTER` (`HIGH`)**: Never add a `NOT NULL` column without a fast default in one lock step — add nullable column -> backfill in batches -> add `NOT NULL` constraint (`NOT VALID` + `VALIDATE CONSTRAINT` on Postgres).
- **`TABLE_REWRITE` / Index Creation (`MEDIUM`)**: Use `CREATE INDEX CONCURRENTLY` on PostgreSQL to avoid blocking writes.
- **Caveat**: Also inspect Prisma/TypeORM/Alembic/Knex code migrations alongside `.sql` files.
