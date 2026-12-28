---
name: debugging-directives
description: Runtime coaching directives for coding agents — reproduce-first debugging, stop path-guessing, grep-before-read, reflect-before-editing on build/test failures, and error-recovery strategy pivots.
aliases: [agent-directives, nudge-directives]
triggers: [reproduce first, path guessing, reflect first, error recovery, retry loop]
allowed-tools: Read, Grep, Glob, Bash, Edit, Write
user-invocable: false
disable-model-invocation: true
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

## stop-investigation-stall
⚠ Investigation stall detected: you have issued repeated read-only calls without making progress. Formulate a concrete root-cause hypothesis now and either run a targeted reproduction command or apply the minimal surgical edit.

## reread-soft
⚠ You already read `{{path}}` in this session and it has not changed on disk. Reuse the content already in context or read a specific line range (`offset`/`limit`) only if needed.

## reread-hard-stop
⛔ Duplicate read blocked for `{{path}}`: the file is unchanged since your earlier read. Do not re-read unchanged files — proceed with `Edit`, `Bash` verification, or inspect a different file.

## persistent-error-loop
⛔ The same error has recurred 3+ times in a row. Stop repeating the failing command/edit unchanged — inspect the exact error message, verify assumptions against disk, and change your strategy.

## batch-reads
⚡ Token & latency efficiency: when inspecting multiple known files, issue parallel `Read` / `Grep` calls in a single turn instead of sequential single-file turns.

## prose-only-output
⚠ Do not stop with prose-only commentary while work remains. Emit the next concrete tool call (`Read`, `Edit`, `Write`, `Bash`, `browser`, or `done`) immediately.
