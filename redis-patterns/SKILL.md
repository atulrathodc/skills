---
name: redis-patterns
description: Apply production Redis/Valkey patterns for caching, rate limiting, distributed locks, streams, and memory safety.
triggers: [redis, valkey, cache stampede, distributed lock, redis streams]
aliases: [redis, valkey]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# Redis / Valkey Production Patterns

Use Redis safely under high concurrency without memory leaks, hot keys, or blocking operations.

## Core Patterns

- **Key naming & TTLs**:
  - Namespace keys consistently (`<service>:<entity>:<id>:<version>`) and set explicit TTLs (`EX`/`PX`) on every cache entry.
  - Add small random jitter to TTLs on popular keys to prevent synchronized cache stampedes.
- **Never block the single-threaded event loop**:
  - Never run `KEYS *` in production — use `SCAN` with bounded `COUNT`.
  - Avoid unbounded `LRANGE 0 -1` or `HGETALL` on huge collections; paginate or use `HSCAN`.
- **Atomicity & concurrency**:
  - Use Lua scripts or `MULTI/EXEC` for check-and-set operations (e.g., sliding-window rate limits).
  - For locks, acquire with `SET key token NX PX ttlMs` and release ONLY via a Lua script comparing the owner `token` before `DEL`.
- **Resilience**:
  - Configure connect/command timeouts and graceful fallback to the primary data store when Redis is used purely as a cache.
  - Pipeline independent reads/writes to eliminate round-trip latency.
