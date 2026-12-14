---
name: api-rate-limiting-client
description: Build resilient HTTP/API clients with exponential backoff, jitter, Retry-After handling, timeouts, and circuit breakers.
triggers: [rate limit, retry backoff, circuit breaker, 429, retry-after, resilient client]
aliases: [retry-backoff, circuit-breaker]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# Resilient API Client & Rate-Limit Handling

Handle upstream throttling, transient 5xx spikes, and hung sockets without cascading failures.

## Core Rules

1. **Always bound timeouts**: Set explicit connect + per-attempt + overall deadline timeouts (`AbortSignal.timeout(ms)`). Never leave an HTTP request without a timeout.
2. **Retry only safe, transient failures**:
   - Retry on network errors, timeouts, `429 Too Many Requests`, and `502`/`503`/`504` (and `500` only if idempotent).
   - Never blindly retry `400`, `401`, `403`, `404`, or `422`.
   - For non-GET mutations, send a deterministic `Idempotency-Key` header before retrying.
3. **Honor `Retry-After` + Full Jitter**:
   - Parse `Retry-After` (delta-seconds or HTTP-date) when present and cap it to a safe maximum.
   - Otherwise use bounded exponential backoff with jitter: `sleep = random(0, min(maxDelay, baseDelay * 2^attempt))` to prevent thundering herds.
4. **Circuit breaker & concurrency cap**:
   - Limit concurrent outbound calls per upstream host.
   - Trip a short-lived circuit breaker when failure rate crosses a threshold so failing upstreams recover instead of exhausting local sockets/threads.
5. **Test deterministically**: Unit-test retry counts, `Retry-After` parsing, abort propagation, and non-retryable 4xx behavior with mocked clocks/transport.
