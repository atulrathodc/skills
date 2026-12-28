---
name: edit-failure-recovery
description: Targeted step-by-step recovery directives for ambiguous, stale, missing, invalid, or no-op file edits.
user-invocable: false
disable-model-invocation: true
---

# Edit Failure Recovery Directives

## old-string-ambiguous
The old_string matched {{count}} locations.
Do NOT submit the same edit again.
1. Identify the exact occurrence that should change (use the match locations above).
2. Include the surrounding line(s) that are unique to that occurrence in old_string.
3. If ALL occurrences are intentionally meant to change, call Edit with replace_all: true.
4. Otherwise modify exactly ONE occurrence with a uniquely-identifying old_string.

## stale-edit
The file version changed or your snapshot is stale — do NOT sleep/wait or repeat this edit unchanged.
1. Call Read on {{target}} ONCE now to load the current version on disk.
2. Re-apply your intended change against the freshly-read lines (or combine remaining edits into one clean Write if rebase budget is exhausted).

## old-string-not-found
`old_string` does not match the current contents of {{target}} (whitespace, indentation, or line drift).
1. Call Read on {{target}} around the target lines (`offset`/`limit`).
2. Copy the exact verbatim lines (without line-number prefixes) into `old_string` and re-apply `Edit`.

## noop-edit
The file already contains the requested content (`old_string` === `new_string` or change already landed). Do NOT repeat the edit — move to verification or the next task step.

## invalid-edit
Edit arguments were malformed or incomplete. Provide non-empty string values for `path`, `old_string`, and `new_string`.
