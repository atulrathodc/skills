---
name: commit-message
description: Write clean Conventional Commit messages grounded in staged diffs and split unrelated changes cleanly.
triggers: [commit message, conventional commit, git commit]
aliases: [commit, conventional-commit]
allowed-tools: Read, Bash
---

# Commit Message Authoring

Craft accurate, concise commit messages that reflect only the staged changes.

## Workflow

1. Inspect staged changes with `git diff --cached --stat` and `git diff --cached` (or `git status -s` if nothing is staged yet).
2. Check recent repository style via `git log -n 10 --oneline` and follow its convention.
3. Use Conventional Commits format when the repo uses it (or has no stricter rule):
   - `<type>(<optional-scope>): <imperative summary <= 72 chars>`
   - Common types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `chore`, `build`, `ci`.
   - Use `!` or a `BREAKING CHANGE:` footer for breaking changes.
4. Add a short body only when the *why* or trade-off is non-obvious — wrap at 72 columns, explain motivation and behavior change rather than restating the diff.
5. If staged files mix unrelated concerns (e.g., a bug fix plus formatting churn), flag it and suggest splitting into atomic commits.
