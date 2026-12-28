---
name: completion-gate-nudges
description: Actionable rejection nudges served by the completion gatekeeper when done() is called before deliverables, builds, runtime runs, or required verification coverage are satisfied.
aliases: [done-gate-nudges, gatekeeper-nudges]
triggers: [completion gate, done rejected, verify before done, missing deliverables]
allowed-tools: Read, Write, Edit, Bash, Grep, Glob
user-invocable: false
disable-model-invocation: true
---

# Completion Gate Rejection Nudges

## zero-change-direct
⚠ You called done() but the workspace still has NO deliverable. This is a READ-ONLY coordinator — you cannot write files yourself. Use your delegate() slot: if the previous implementer landed nothing the slot was restored, so call delegate() again with the full task and let the implementer write the deliverable. Only call done() once the file exists on disk.

## zero-change
⚠ You called done() but changed NO files. This task asks you to BUILD/CREATE something — reading, listing, and searching is not the deliverable. Actually write the implementation now with Write/Edit, then verify it with a build/test/run command, then call done().

## task-relevance
⚠ Your done() summary does NOT address the task. The task asked about: "{{taskSnippet}}" — key terms: {{taskTerms}}. Your summary is about: "{{summarySnippet}}" — unrelated. Do NOT claim completion of something else. Actually build/implement the requested deliverable, verify it (build + runtime), and only then call done() with a summary that reflects THIS task.

## build-verify-failed
⚠ Your last build/test FAILED ({{lastError}}) and you have not verified a fix since. Reflect on that error output first — READ THE ERROR OUTPUT ABOVE, identify the ROOT CAUSE, then Edit/Write the fix, re-verify with Bash, and only then call done().

## build-verify-unverified
⚠ You changed {{filesCount}} file(s) but have not run any build/test/run command since the last edit to verify them. Run the program or a build with Bash and confirm it works before calling done().

## program-run
⚠ You built a program but never RAN it at runtime — compiling alone is not enough: a program that compiles but crashes is not done. Run the actual deliverable (e.g. 'java Main', 'node app.js', 'python3 main.py', './binary', {{startHint}}) and confirm it executes, then call done(). A bare echo/assertion does not count as a runtime run.

## task-components
⚠ Your task names the whole deliverable (e.g. "angular and springboot" = frontend AND backend), but not every component is done: {{problems}}. A task that names multiple components is NOT done until EVERY named component exists AND runs at runtime. {{missingGuidance}}{{unverifiedGuidance}}Then call done(). Do not claim the full task is complete when a named component is absent or unverified.

## verify-coverage-footer
Required verification cannot be satisfied by OTHER evidence: a required {{unmet}} check needs evidence of that SAME category, produced AFTER the last edit — a build/test/curl does not satisfy a BROWSER or HTTP requirement.

## runtime-verify
Runtime verification (headless browser / e2e) is OPTIONAL and could not be executed in this environment. Do NOT ask the user whether to run it again. Record the limitation in the summary's Verification section, complete all OTHER useful verification (build/tests), and call done() once with the updated summary.

## default
⚠ Verification is incomplete before done(). Run a build/test check and call done() again.

## no-new-evidence-warning
⚠ You re-attempted done() without running any new build, test, or runtime verification command since the previous rejection. Run a real verification command that produces fresh evidence before calling done() again.

## no-new-evidence-critical
⚠️ CRITICAL: You have called done() without producing new verification evidence. You MUST execute a verification command (e.g. tests, build, or syntax check with Bash) to produce concrete evidence before calling done() again. Calling done() repeatedly without new verification evidence will terminate execution.
