---
name: safe-git-hygiene-and-push
description: Execute non-interactive, anti-stuck Git operations with stale lock cleanup, pre-push GH013 secret scanning, and >10 MiB binary / Git LFS hygiene.
aliases: [safe-push, git-lfs-hygiene]
triggers: [GH013, stale git lock, index.lock, large binary git, git lfs push]
allowed-tools: Bash, Read, Edit, Grep
argument-hint: "[remote] [branch]"
---

# Safe Git Hygiene, Secret Scan & Anti-Stuck Push

Follow Mini's 7-step `safePush` discipline (`src/repository/gitManager.ts`):
1. **Non-Interactive Env**: Always run git network ops with `GIT_TERMINAL_PROMPT=0` and SSH `BatchMode=yes` so credential prompts never hang the agent.
2. **Stale Lock Cleanup**: Remove `.git/index.lock` only after confirming age `> 15s` and zero active `git` PID holding it.
3. **Pre-Push Secret Scan (`GH013` Prevention)**: Scan staged diffs (`git diff --cached`) for private keys (`BEGIN * PRIVATE KEY`), AWS keys (`AKIA[0-9A-Z]{16}`), tokens (`ghp_`, `hf_`, `sk-`), and `.env*` files before committing — run `security-scan` as defense in depth.
4. **Large Binaries & Artifacts**: Never commit `node_modules/`, `dist/`, `.mini/`, `.sqlite`, model weights, or archives `> 10 MiB`; add to `.gitignore`/`.dockerignore` or configure `git lfs track` via `.gitattributes` prior to `git add`.
