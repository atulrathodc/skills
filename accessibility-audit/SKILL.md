---
name: accessibility-audit
description: Audit and fix WCAG 2.2 AA accessibility issues including keyboard navigation, focus management, ARIA, and contrast.
triggers: [accessibility, a11y, wcag, screen reader, aria, keyboard navigation, focus trap]
aliases: [a11y, wcag]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# Accessibility (WCAG 2.2 AA) Audit & Remediation

Make interactive interfaces fully operable by keyboard and screen reader without breaking visual design.

## Audit Checklist

1. **Semantic HTML first**: Use native `<button>`, `<a href>`, `<input>`, `<label for>`, `<nav>`, `<main>`, and heading hierarchy (`h1`→`h2`→`h3`) instead of clickable `<div>`/`<span>` elements.
2. **Keyboard operability & focus**:
   - Every interactive control must be reachable via `Tab` and activatable via `Enter`/`Space`.
   - Maintain a visible focus ring (`:focus-visible`) — never `outline: none` without a clear replacement.
   - Modals/dialogs must trap focus while open, close on `Escape`, and restore focus to the triggering element on close.
3. **Accessible names & ARIA**:
   - Icon-only buttons need `aria-label` or visually hidden text.
   - Form controls need associated `<label>` elements and `aria-describedby` / `aria-invalid` for validation errors.
   - Dynamic status updates (toasts, live errors) use `role="status"` (`aria-live="polite"`) or `role="alert"`.
4. **Color & motion**:
   - Maintain contrast >= 4.5:1 for normal text and >= 3:1 for large text and UI boundaries.
   - Never convey state by color alone; pair with icon or text. Respect `prefers-reduced-motion`.
