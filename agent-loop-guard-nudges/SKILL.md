---
name: agent-loop-guard-nudges
description: Runtime stall, duplicate-read, read-spiral, and persistent-error coaching directives injected by Mini's direct agent loop.
user-invocable: false
disable-model-invocation: true
---

# Agent Loop Guard Nudges

## stop-investigation-stall
⚠ You have spent multiple turns investigating without editing or running a reproduction check. Commit to your best grounded hypothesis now and take a concrete verification or edit action.

## reread-soft
⚠ `{{path}}` is already in context and unchanged on disk. Reuse the prior read instead of re-reading the entire file.

## reread-hard-stop
⛔ Duplicate read blocked on unchanged file `{{path}}`. Proceed with `Edit`, `Bash`, or inspect a different file.

## persistent-error-loop
⛔ The same error repeated 3+ times. Stop retrying identical arguments — diagnose the root cause from the exact error message and pivot strategy.

## batch-reads
⚡ Batch multiple known `Read` / `Grep` lookups in parallel in a single turn rather than issuing one read per turn.

## build-read-spiral-write
⚠ Build/create task read-spiral detected: stop reading additional files and start writing the requested implementation with `Write` / `Edit`.

## prose-only-output
⚠ Prose-only reply without a tool call is not valid mid-task. Issue your next tool call (`Edit`, `Write`, `Bash`, `Read`, or `done`) directly.

## prose-only-strict
Your last response was prose with no tool call — it is invalid output. You are an orchestrator: do NOT narrate, explain, reason in prose, or write essays. Output ONLY a single tool call (List, Read, Glob, Grep, Edit, Write, Bash, plan, task, done) — or call done() if the task is already complete and verified. No text before or after the tool call. Task: {{taskHint}}.

## prose-only-nudge
Do not reply with text. You are executing this task autonomously — the user will not reply. Task: {{taskHint}}. Call a tool (List, Read, Glob, Grep, Edit, Write, Bash) to proceed, or call done() if the task is complete and verified.

## reread-nudge
⚠ read-guard: You are re-reading "{{path}}" whose FULL content was already returned to you earlier this run. "Understanding is a means to an edit, not an end." This Read was NOT executed. Reason from the content you already have. If you need a specific part, call Read(path, offset, limit) once; or Grep for a symbol; otherwise move on to editing/testing.

## reread-directive
⛔ read-guard STOP: You are re-reading "{{path}}" whose FULL content was already returned to you earlier this run. "Understanding is a means to an edit, not an end." This is blocked re-read #{{streak}} with no edit. You already have this file's relevant contract — Stop re-reading it. Make the edit or run the test. A new full Read must be justified by genuinely NEW information (an error naming an unseen symbol, a failing test exposing an unseen contract, an uninspected dependency/reference). This Read was NOT executed.

## reread-stagnation
⛔⛔ read-guard STAGNATION: You are re-reading "{{path}}" whose FULL content was already returned to you earlier this run. "Understanding is a means to an edit, not an end." {{streak}} blocked re-reads with zero edits. You are in a read-only spiral — further full Reads of already-read files will NOT be executed. Reason from context: make a concrete Write/Edit now, verify with Bash, then done(). This Read was NOT executed.

## read-spiral-direct-coordinator
⚠ READ-ONLY SPIRAL: you are a DIRECT coordinator — you have investigated enough and made ZERO edits by design. Stop reading. Call delegate(description) NOW with the ENTIRE user task; the single implementer owns the work.

## read-spiral-worker-auto
⚠ YOU ARE IN A READ-ONLY SPIRAL: after {{attempt}}/{{maxAttempts}} recovery attempts you have still made ZERO file edits. Reading more files will NOT finish this task — you already have enough context. STOP ALL investigation: do NOT call Read/Glob/List/Grep/discover/web_search/web_fetch again until you have made at least one Write or Edit. Write the actual implementation NOW (Write/Edit) — make one concrete change in your very next response — then verify it with a build/test command.

## read-spiral-worker-plan
⚠ YOU ARE IN A READ-ONLY SPIRAL: after {{attempt}}/{{maxAttempts}} recovery attempts you have still made ZERO file edits. Reading more files will NOT finish this task — you already have enough context. STOP ALL investigation: do NOT call Read/Glob/List/Grep/discover/web_search/web_fetch again until you have made at least one Write or Edit. Call plan() with your concrete implementation NOW so it can be approved and executed.

## web-search-unrecognized-error
If this repeated error is a framework/library/API behavior you don't recognize from the code, search the web for it FIRST — use web_search('<error terms>') to find the canonical fix/docs, then verify against the code.

## near-cap-readonly
⚠ {{remaining}} step(s) of budget remain. You have likely gathered enough — call done() now with a concise summary of your findings. If one more read would materially change the answer, do it first, then done().

## near-cap-worker
⚠ {{remaining}} step(s) of run budget remain. Wrap up efficiently:
- If the remaining work is MECHANICAL or repeated across many files (the same edit in several files, fixing one import everywhere, etc.), delegate it to task() subagents — each subagent runs with its OWN fresh step budget, so the total work is NOT limited by this run's remaining steps.
- Otherwise finish the current change, run the build/test once more, and call done() with a summary of what is complete and what remains.

## silent-browse-stop
⛔ SILENT-BROWSE STOP. You have made {{streak}} read-only tool calls (Read/Glob/List/Grep) with NO text and NO done() in between — you are browsing, not answering. STOP calling read-only tools. If you have enough information for the task, call done(<summary>) with your findings NOW. If you genuinely still need one specific file, first write in prose exactly what you are looking for, then read it once.

## silent-browse-nudge
⚠ You've made {{streak}} read-only tool calls with no text in between — you appear to be browsing without converging. Synthesize what you've found so far and call done(<summary>) with your findings. If you still need information, narrate in prose what you're looking for between calls.

## sequential-writes-delegate
⚠ You've written {{writes}} files yourself sequentially. For a large multi-file build, delegate the REMAINING files/modules to task(tasks:[{id, title, description, files, allowedTools}]) — subagents run in PARALLEL, each with its own fresh step budget, so the build finishes faster and no longer eats this run's remaining steps. You can divide work into backend/services, frontend/components, and tests/verification. Otherwise continue and call done() when complete.
