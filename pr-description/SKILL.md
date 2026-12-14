---
name: pr-description
description: Generate a clear, reviewer-friendly pull request description from git diff and commit history.
triggers: [pull request, pr description, pr summary, open pr]
aliases: [pr, pull-request]
allowed-tools: Read, Grep, Glob, Bash
argument-hint: "[base-branch]"
---

# Pull Request Description

Generate a concise, factual PR description grounded strictly in the actual diff — never invent changes or claims not present in git.

## Workflow

1. Inspect the branch diff against the target base branch (default `main` or `$1`):
   - `git log --oneline <base>..HEAD`
   - `git diff --stat <base>..HEAD`
   - Read key hunks in `git diff <base>..HEAD` to understand intent, edge cases, and behavioral shifts.
2. Structure the PR description cleanly:
   - **Summary**: 2–4 bullets describing *what* changed and *why* (user/system impact, not a file-by-file transcription).
   - **Key Changes**: Group notable modifications by area (API, UI, data, tests) with exact file paths.
   - **Verification**: Exact test/build commands run and their observed outcomes. Never mark checkboxes for checks that were not executed.
   - **Risks & Rollback**: Migrations, env vars, breaking changes, or feature flags reviewers should watch for.
3. Keep the tone direct and scannable so reviewers can assess correctness in under 2 minutes.
