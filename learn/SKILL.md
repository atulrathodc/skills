---
name: learn
description: Deeply inspect and onboard onto a project or subsystem — mapping tech stack, architecture, core data flows, conventions, and real build/test commands.
triggers: [learn codebase, onboard, understand project, project walkthrough, learn architecture]
aliases: [onboard, walkthrough]
allowed-tools: Read, Grep, Glob, List
argument-hint: "[area|module|file]"
user-invocable: true
---

# Project Learning & Onboarding (`/learn`)

Systematically learn the repository (or the specific subsystem requested in `$ARGUMENTS`) and produce a clear, grounded engineering brief so you can work in it with full confidence.

**Mode**: Strictly read-only discovery — do **not** edit, write, or delete any repository files unless explicitly asked afterwards.

## 1. Establish Project Identity & Stack
- Inspect the root directory and primary manifests (`package.json`, `pyproject.toml`, `requirements.txt`, `Cargo.toml`, `go.mod`, `pom.xml`, `build.gradle`, `Dockerfile`, `docker-compose.yml`, `MINI.md`, `CLAUDE.md`, `README.md`).
- Identify:
  - Languages, frameworks, runtime versions, and package manager.
  - Monorepo / microservices layout (if multiple apps or services exist).
  - External dependencies (databases, queues, caches, third-party APIs, cloud/deploy targets).

## 2. Map Architecture & Module Boundaries
- Trace the top-level directory tree and major modules/packages.
- Identify the main entry points (server bootstrap, CLI entry, frontend root, mobile entry, background workers).
- Map how modules communicate (HTTP/REST, GraphQL, gRPC, Kafka/events, IPC, shared libraries) and where shared types/contracts live.

## 3. Trace Core Execution & Data Flow
- If `$ARGUMENTS` names a specific feature, module, or file, focus deeply on that slice; otherwise trace the 1–2 primary user/request flows end-to-end.
- Follow the real call chain using exact `path:line` references and real symbol names (route/handler → service/domain → persistence/external I/O → response/UI).
- Note state management, configuration/env loading, auth/middleware, and error-handling conventions.

## 4. Discover Real Commands & Workflows
- Extract the **exact** verified commands from manifests, `Makefile`, scripts, or CI workflows:
  - Install / setup
  - Local dev / run
  - Typecheck / lint / format
  - Unit, integration, and E2E tests
  - Build / package / deploy
- Never guess or fabricate commands that do not exist in the repo.

## 5. Surface Conventions, Gotchas & Risks
- Coding style, naming patterns, and architectural invariants (e.g., strict layering, immutability, generated files not to hand-edit).
- Required environment variables / secrets (names only — **never** print secret values).
- Known sharp edges, fragile coupling, or TODO/tech-debt hotspots observed in code.

## Output Format
Present a concise, scannable brief with:
1. **Project Overview & Stack** (2–4 bullets)
2. **Architecture & Directory Map** (compact tree or table of key modules)
3. **Key Flows & Entry Points** (with real `file:line` and symbol names)
4. **Verified Dev / Build / Test Commands**
5. **Conventions, Env Vars & Gotchas**
