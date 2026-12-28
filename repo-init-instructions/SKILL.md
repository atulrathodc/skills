---
name: repo-init-instructions
description: Initialize or non-destructively refresh MINI.md or CLAUDE.md with verified build, test, lint commands, stack architecture, and repository conventions (/init).
aliases: [init-repo-docs, generate-mini-md]
triggers: [initialize MINI.md, create CLAUDE.md, update project instructions]
allowed-tools: Read, Glob, Grep, Write, Edit, Bash
argument-hint: "[MINI.md|CLAUDE.md]"
---

# Repository Instructions Initializer (`/init`)

## 1. Target File & Non-Destructive Merge Rule
- Prefer updating `CLAUDE.md` if it already exists on disk; otherwise target `MINI.md` (unless the user specifies `$ARGUMENTS`).
- **Never blindly overwrite** an existing hand-curated instruction file: read existing sections first and preserve custom domain rules, architecture notes, and forbidden-action constraints via surgical `Edit`.

## 2. Verified Metadata Checklist
Inspect real manifests (`package.json`, `tsconfig.json`, `Cargo.toml`, `pyproject.toml`, `pom.xml`, `Makefile`, `.github/workflows/*`) and verify:
- **Exact Build, Typecheck, Lint & Single-Test Commands** (especially how to run one targeted test file fast).
- **Architecture & Directory Map**: key entrypoints, module boundaries, database/state location, and codegen/build output dirs.
- **Coding & Verification Conventions**: module system (ESM `.js` imports vs CJS), error-handling patterns, and mandatory pre-completion checks.
