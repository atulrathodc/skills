---
name: backend
description: Minimal zero-dependency Node.js HTTP REST, JSON body parsing, CORS, health-probe, and graceful-shutdown backend service patterns.
aliases: [minimal-node-backend, node-http-server]
triggers: [minimal backend, node http server, healthz endpoint, zero-dep api]
allowed-tools: Read, Write, Edit, Bash
---

# Minimal Node.js Backend Service Playbook

Reference playbook and bundled starter (`server.js`) for building fast, dependency-free or lightweight Node.js HTTP APIs with deterministic port binding and health checks.

## 1. Core Server Invariants
- Honour `process.env.PORT` with a sensible default, emit structured JSON errors (`Content-Type: application/json`), cap request body size to prevent memory exhaustion, and expose `GET /health` returning HTTP `200`.
- Handle `SIGINT` / `SIGTERM` via `server.close()` so hot-restarts and integration tests never leak bound ports (`EADDRINUSE`).

## 2. Verification
- Start the server in the background or probe directly with `curl -sf http://127.0.0.1:<port>/health`, exercise primary CRUD/error routes, and verify non-2xx validation payloads before calling `done()`.
