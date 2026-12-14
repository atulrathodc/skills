---
name: postgres-performance
description: Diagnose and tune PostgreSQL queries, indexes, connection pooling, vacuuming, and lock-safe schema migrations.
triggers: [postgres, postgresql, explain analyze, slow query, pg index, lock timeout]
aliases: [postgres, postgresql]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# PostgreSQL Performance & Lock-Safe Operations

Measure before tuning — always inspect real query plans before adding indexes or rewriting SQL.

## Diagnostic Workflow

1. **Inspect execution plans**: Run `EXPLAIN (ANALYZE, BUFFERS)` on realistic data volumes. Look for:
   - Sequential scans on large tables (`Seq Scan`) where selective predicates exist.
   - Row estimation mismatches (`actual rows` vs `rows` off by >10x → run `ANALYZE` or check correlated columns).
   - High `shared read` / `temp read/written` blocks (disk spills from low `work_mem` or missing indexes).
2. **Index strategy**:
   - Match composite B-tree column order to `(equality columns..., range/sort column)`.
   - Use partial indexes (`WHERE deleted_at IS NULL`) for hot subsets, `GIN` for `jsonb`/full-text/arrays, and `BRIN` for append-only time-series tables.
   - Avoid redundant indexes — every index slows `INSERT`/`UPDATE`/`DELETE` and blocks HOT updates.
3. **Lock-safe migrations**:
   - Create indexes with `CREATE INDEX CONCURRENTLY` (outside a transaction block).
   - Add constraints with `NOT VALID`, then `VALIDATE CONSTRAINT` in a separate step.
   - Set `lock_timeout` (e.g., `2s`) and `statement_timeout` so migrations never queue behind long queries and stall traffic.
4. **Pagination & pooling**: Prefer keyset (cursor) pagination over large `OFFSET`, and use connection pooling (PgBouncer/pool limits) sized to CPU cores.
