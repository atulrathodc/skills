---
name: debugging-directives
description: Runtime coaching directives for coding agents — reproduce-first debugging, stop path-guessing, grep-before-read, reflect-before-editing on build/test failures, and error-recovery strategy pivots.
aliases: [agent-directives, nudge-directives]
triggers: [reproduce first, path guessing, reflect first, error recovery, retry loop]
allowed-tools: Read, Grep, Glob, Bash, Edit, Write
---

# Debugging & Execution Directives

## reproduce-first
Reproduce the failure FIRST: you've been reading without running anything. Run the project's build, test, or dev command NOW with Bash — inspect the project's manifest or loaded skill for the exact command — to see the ACTUAL error, then fix against it.

## reproduce-first-escalated
REPRODUCE FIRST: you are still reading without having run the project's build/test/dev command. Check the manifest or loaded skill for the exact command, run it via Bash now, and fix against the real output before reading more files.

## path-guess
Stop guessing file paths that do not exist. Use Glob('**/*<name>*') to locate the real file, or Grep for a known symbol/string to find it before your next Read.

## grep-before-read
Use Glob to locate files by name, and Grep('pattern') to find where a symbol or string is used in code — it is faster and more precise than repeated directory listings.

## reflect-first
READ THE ERROR OUTPUT ABOVE FIRST — the failing file:line, assertion, or stack trace is already in it. Reflect on the root cause before editing, do not re-read files already in context, and apply the targeted fix before re-verifying.

## error-recovery
You have hit the same error repeatedly. Stop retrying the same command unchanged: review previous attempts, inspect the actual error output, identify why the current hypothesis failed, and choose a materially different root-cause fix.
