---
name: regex-engineering
description: Design, explain, test, and harden regular expressions against edge cases and catastrophic backtracking (ReDoS).
triggers: [regex, regexp, regular expression, redos, backtracking]
aliases: [regex, regexp]
allowed-tools: Read, Edit, Write, Bash
---

# Regex Engineering & ReDoS Hardening

Write readable, linear-time regular expressions and verify them against adversarial inputs.

## Core Principles

- **Know when NOT to use regex**: Never parse nested HTML/XML, JSON, SQL, or balanced parentheses with regex — use a real parser.
- **Prevent catastrophic backtracking (ReDoS)**:
  - Avoid nested quantifiers like `(a+)+`, `(a|aa)+`, `([a-zA-Z]+)*`, or overlapping alternations inside repetition.
  - Replace greedy `.*` with negated character classes (`[^"\n]*`, `[^/]+`) and explicit anchors (`^`, `$`, `\b`).
  - Bound repetitions (`{1,256}`) on untrusted input and enforce an input length cap before matching.
- **Clarity & maintainability**:
  - Use named capture groups `(?<name>...)` when extracting 2+ fields.
  - Document non-trivial patterns with inline comments or compose them from small named fragments.
- **Verification**:
  - Test positive matches, negative non-matches, empty strings, Unicode/multiline edge cases, and a long adversarial near-match string (e.g., 50k chars) to confirm sub-millisecond runtime.
