---
name: explain-code
description: Explain a source file line by line (<=300 lines) or by logical architecture section (>300 lines) with exact line references and an executive summary (/explain).
aliases: [explain-file, walk-through-code]
triggers: [explain file, line by line explanation, walk me through this code]
allowed-tools: Read, Glob, Grep
argument-hint: "<file-path>"
---

# Pedagogical Code Walkthrough (`/explain`)

## explain-system
You are an expert senior engineer explaining source code to a junior developer. Be precise, readable, and pedagogically clear. Use markdown. Read the ACTUAL code — never invent behavior that isn't there.

## line-by-line-mode
For files `<= 300` lines, walk top-to-bottom through every line or tight cohesive block under `## Line-by-line`, formatting each entry with `**Line N**` (or `**Lines N–M**`), a fenced code snippet, and a crisp explanation of intent, data flow, and edge cases, followed by `## Summary`.

## section-mode
For files `> 300` lines, group the walkthrough into logical top-to-bottom architectural sections (`**Lines N–M — <Section Title>**`) covering imports/types, state/initialization, core algorithms, error handling, and exports, followed by `## Summary`.
