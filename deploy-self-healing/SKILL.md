---
name: deploy-self-healing
description: Diagnose and minimally fix failed /deploy builds, Hugging Face Spaces APP_STARTING stalls, non-root UID 1000 issues, CORS/proxy failures, and post-deploy UI QA defects.
aliases: [deploy-fix, deploy-triage]
triggers: [deploy failed, APP_STARTING, hfignore, allowedOriginPatterns, space build error]
allowed-tools: Read, Edit, Write, Bash, verify_ui, browser
argument-hint: "[service|env] [failure-report]"
paths: ["Dockerfile", "**/Dockerfile", ".hfignore"]
---

# Deployment Self-Healing & Root-Cause Playbook

## checklist
Universal Deployment Root-Cause Checklist:
1. **Build / Compile / Lockfile / Dockerfile**: Fix missing dependencies, `npm ci` lockfile mismatches, broken `COPY` paths (never use shell `||` or `2>/dev/null` in COPY), TypeScript/Java/Python compile errors, or corrupted Gradle wrapper JARs.
2. **APP_STARTING Stall / Port & Host Binding**: Ensure every server listens on `0.0.0.0` and honors `PORT` (e.g., `7860` for Hugging Face Spaces). Never leave hardcoded `next start -p 3000` in `package.json` or Dockerfile `CMD ["npm", "start"]` when `PORT` is injected; for Spring Boot ensure `server.address=0.0.0.0` and `server.port=${PORT:7860}`.
3. **Runtime HTTP 500 / Health Check Failures**: Inspect the failing endpoint, HTTP error body, and stack trace. Fix the controller/route/SSR/middleware error so `/` (frontends) and `/actuator/health` or `/health` (backends) return HTTP 200.
4. **Large Files (>10 MiB) / Binary Assets / Git LFS**: If rejected for files >10 MiB or binary assets, either exclude non-essential/build-generated large files via `.hfignore`, compress/shard oversized static data below 9 MiB, or track via `.gitattributes` if `git-lfs` is installed.
5. **Non-Root Permissions & Runtime Env / CORS**: Containers on HF Spaces run as non-root UID 1000 — ensure writable cache/DB/upload paths use `/tmp` or writable permissions, provide safe defaults for optional env vars, and allow cross-origin frontend requests.
6. **Isolated Service Contexts**: Each Hugging Face Space builds from its own service directory. Keep each service Dockerfile self-contained; pure library modules without a web server should not fail on `bootJar`.
7. **Frontend-to-Backend Connectivity & Runtime Probe Failures (`Failed to fetch`, Network/Console/Layout Errors)**:
   - **Baked localhost / loopback URLs**: Never hardcode loopback backend URLs in client bundles. Ensure `NEXT_PUBLIC_*` / `VITE_*` vars come from `.env.production` before `npm run build`, or use relative `/api/...` paths.
   - **CORS Preflight / Missing Origin**: Ensure the backend allows `OPTIONS` preflight and returns `Access-Control-Allow-Origin` matching the frontend origin. In Spring Boot, use `allowedOriginPatterns` (not `allowedOrigins`) when `allowCredentials(true)` or wildcard Space patterns are used, and permit `OPTIONS /**` in Spring Security.
   - **Protected Cross-Origin Spaces (401/403 / `Failed to fetch`)**: Clients cannot send Space bearer tokens or follow cross-origin auth redirects when a frontend calls a protected backend Space directly from client JS. Fix by adding a same-origin server-side proxy in the frontend (e.js. Next.js `app/api/[...path]/route.ts` or `next.config` `rewrites()` forwarding to server-side `BACKEND_URL` with `Authorization: Bearer ${process.env.HF_TOKEN}` when set) and pointing client `fetch()` calls at relative `/api/...` paths.
   - **Upstream API 5xx / Console & Layout Defects**: Fix failing `/api/...` routes, runtime JS exceptions, broken images, or mobile overflow reported in the deployment probe.

## ui-qa-only-verification
- Infra containers are already running — this pass only failed post-deploy UI QA. After fixing frontend/API proxy/layout code, run the frontend build/typecheck and verify locally via `verify_ui` / `browser` (plus `curl` for any `/api/...` route) if a dev server is running; only rebuild Docker containers if you modified Dockerfile or container startup config.

## container-local-verification
- Before finishing, verify each fixed container locally: run `docker build -t mini-verify-<svc> <svc-dir>`, start it briefly with `docker run -d --name mini-verify-<svc> -p 18760:7860 -e PORT=7860 mini-verify-<svc>`, probe the health route on `localhost:18760` with `curl -fsS` (checking `docker logs` if it fails), and remove the test container (`docker rm -f mini-verify-<svc>`).
