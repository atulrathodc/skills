---
name: verification-nudges
description: Post-edit smoke check, regression test enforcement, and compile-failure nudges used by the execution verifier.
aliases: [smoke-nudges, regression-nudges]
triggers: [smoke check, regression check, compile error, post-edit verification]
allowed-tools: Bash, Read, Edit
user-invocable: false
disable-model-invocation: true
---

# Verification Nudges

## smoke-nudge-with-cmd
⚡ SMOKE (quick check): you edited source but haven't run a check since. Run `{{cmd}}` now to catch syntax/type errors early — do not wait until done().

## smoke-nudge-generic
⚡ SMOKE (quick check): you edited source but haven't run a check since. Run a quick compile/typecheck now to catch errors early.

## regression-nudge
⚠ REGRESSION: this repo has existing tests and you changed SOURCE — a passing build is NOT enough. Run the affected tests first (`{{cmd}}`), then the full suite, before done(). If a test is now failing, fix the root cause — do not claim success while existing functionality is broken.

## smoke-gate-failed
❌ SMOKE check failed: your change has compile/syntax errors.
  • {{diagnostics}}{{more}}
Fix the errors above, then re-verify.
