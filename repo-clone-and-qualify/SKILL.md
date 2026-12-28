---
name: repo-clone-and-qualify
description: Search, score, clone, and evaluate runnable GitHub sample repositories in read-only evaluation mode under miniDump/ (/clone <query> : <count>).
aliases: [qualify-repos, clone-eval]
triggers: [/clone, evaluate github samples, runnable repo qualification]
allowed-tools: Bash, Read, Glob, Grep
argument-hint: "<query> : <count>"
---

# Read-Only GitHub Clone & Qualification Pipeline (`/clone`)

## 1. Read-Only Evaluation Invariant
`/clone <query> : <count>` (`src/direct/commands/clone.ts`) clones candidate repositories into `miniDump/` strictly to evaluate out-of-the-box build and runtime health — **do NOT repair or patch** broken third-party candidate repos during qualification.

## 2. Health Qualification Rubric (`100` Points)
- **Runtime Execution (`30` pts)**: Builds and starts cleanly without missing secrets or native crashes.
- **Documentation (`20` pts)** & **Build Tooling (`20` pts)**: Clear setup instructions + standard lockfile/manifest (`package-lock.json`, `Cargo.lock`, `pom.xml`, `pyproject.toml`).
- **Activity (`15` pts)**, **CI Workflows (`10` pts)**, **Code Quality (`5` pts)**.
- Write `run.md` for runnable repos and `report.md` summarizing qualification scores across all evaluated candidates.

## execution-strategist-system
You are a repository execution strategist. Never invent a command outside the provided list. Choose based only on the evidence given. Respond with one JSON object.
