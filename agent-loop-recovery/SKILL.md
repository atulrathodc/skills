---
name: agent-loop-recovery
description: Recover from repeated failures, stalled execution, and tool-call loops.
allowed-tools: Read, Grep, Bash
---

# Agent Loop Recovery

When execution appears stuck:

1. Detect repeated tool calls, commands, files, or errors.
2. Determine whether the agent is making meaningful progress.
3. Feed the latest failure and relevant evidence back into the next reasoning step.
4. Do not blindly repeat an unsuccessful action.
5. Change strategy when the same approach fails repeatedly.
6. Preserve successful work already completed.
7. Read `.mini/loop-resume.json` when available.
8. Continue from the last known progress point instead of restarting discovery.
9. Recalculate the remaining task scope after recovery.
10. Stop only when:
   - the task is complete,
   - the task is genuinely blocked,
   - or required information/action is unavailable.

A loop detection event is a recovery signal, not automatically a fatal error.

Never ask the user for additional budget merely because a recovery cycle occurred.

## recovery-header
⚠ LOOP GUARD INTERVENTION (`{{loopType}}`): stop repeating the current action pattern and switch to an evidence-driven recovery plan.

## repeated-failure-strategy
You hit the same failure signature multiple times. Do NOT re-run the same command or re-apply the same edit:
1. Read the exact compiler/runtime/test error line and stack frame.
2. Inspect the root-cause symbol and caller contract on disk.
3. Apply a different, root-cause fix before re-running verification.

## stagnation
Multiple turns elapsed with zero file changes and zero new diagnostic signal. Stop open-ended browsing — commit to a concrete hypothesis, edit the target file or run one decisive reproduction command.

## path-repeat
You are repeatedly touching or reading the same path without converging. Read the full target function once, plan the complete fix, and apply it cleanly in a single `Edit` or `Write`.

## post-edit-drift
You edited source files and drifted into unrelated exploration without verifying your changes. Run a smoke compile or targeted test on your modified files immediately.

## build-blocked-verification
When the primary build/test runner (`mvn`, `npm test`, `cargo`, `pytest`) is blocked by environment or missing toolchain capability, do NOT loop on the broken runner: run syntax/AST/level-0 verification and document the environment blocker honestly.

## loop-recovery-intro
LOOP DETECTED.

Your recent actions are not producing new information.

You may be repeating a previous approach.
Review the previous attempts and choose a materially different approach if they have not produced progress.

## replan-required
REPLAN REQUIRED — this approach has failed repeatedly. Re-evaluate assumptions, the dependency chain, callers, tests, and architecture before choosing a different solution strategy.

## different-approach-steps
Use a different approach:
1. Inspect an already discovered candidate file.
2. Search for the target symbol/reference (Grep, not Glob).
3. Inspect imports/usages.
4. Inspect the parent module.
5. Begin implementation using existing evidence.

Produce a MATERIALLY DIFFERENT STRATEGY before continuing. Choose ONE approach now.

## req-repeated-failure
Recovery requirements:
1. Do NOT execute another build/test command of the same kind yet.
2. Do NOT vary command flags as a substitute for a new strategy.
3. Inspect existing command output / error logs already returned.
4. Identify the first actionable/root error.
5. Inspect the relevant source/configuration.
6. Form a concrete hypothesis.
7. Produce a materially different strategy (read → diagnose → edit) before resuming.

## req-stagnation
Recovery requirements:
1. Stop searching/reading — you have enough information.
2. Call plan() with a concrete implementation and make the changes, or call done() with your findings.

## req-path-repeat
Recovery requirements:
1. Do NOT re-read/re-list the invalid path.
2. Use the nearest matches from the error, or Glob/List the parent directory to rediscover the real path.

## req-post-edit-drift
POST-EDIT DRIFT — you made a code change but have not verified it. STOP broad exploration.
Recovery requirements:
1. Run the targeted test/build to VERIFY your latest change.
2. Inspect ONLY the verification output and the source/configuration relevant to it.
3. If it fails, make a TARGETED fix and re-verify.
4. Do NOT list/search the whole repository or re-read unrelated files.
5. When the change is verified (tests/build pass), call done().

## req-build-blocked
VERIFICATION REQUIRED — a build/test strategy is blocked ({{blockedBuild}}).
You still need to verify the latest changes WITHOUT repeating the blocked strategy.
Choose a TARGETED alternative that produces NEW evidence:
  - inspect the captured compiler/build error already returned
  - inspect ONLY the changed files and the relevant configuration/dependencies
  - run an available targeted verification method (a single test, a static check)
  - make a targeted fix if the error points to one
Do NOT run the blocked command, and do NOT perform broad repository exploration.
