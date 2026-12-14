---
name: changelog-generation
description: Generate grouped Keep-a-Changelog entries and release notes from git history since the last tag.
triggers: [changelog, release notes, whats new]
aliases: [changelog, release-notes]
allowed-tools: Read, Grep, Glob, Bash
argument-hint: "[from-tag..to-ref]"
---

# Changelog & Release Notes Generation

Produce accurate, user-facing release notes directly from git history.

## Workflow

1. Identify the commit range: use `$1` if provided, otherwise find the latest tag with `git describe --tags --abbrev=0` and inspect `<last-tag>..HEAD`.
2. Read commit subjects and bodies (`git log --no-merges --pretty=format:"%h %s" <range>`) and inspect key diffs for ambiguous commits.
3. Group entries into standard Keep-a-Changelog sections (omitting empty sections):
   - **Breaking Changes** (always first, with migration guidance)
   - **Added** — new user-visible features or APIs
   - **Changed** — behavior updates or improvements
   - **Fixed** — bug fixes with user-visible impact
   - **Security** — vulnerability fixes and hardening
   - **Deprecated / Removed**
4. Filter out internal noise (merge commits, WIP commits, lint-only tweaks) unless they affect consumers.
5. Write each bullet from the user's perspective, citing PR/issue numbers or short commit hashes when present.
