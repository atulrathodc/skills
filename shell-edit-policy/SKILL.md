---
name: shell-edit-policy
description: Directives served when an agent attempts to write files via shell redirection or modify files outside its delegated scope.
aliases: [shell-write-policy, scope-boundary-policy]
triggers: [shell file write, out of scope write, sed -i, echo redirect]
allowed-tools: Write, Edit, Read
user-invocable: false
disable-model-invocation: true
---

# Shell Edit & Scope Policy Directives

## shell-edit-header
⛔ You keep editing files via shell commands, which is not allowed — those changes are invisible to verification.

## shell-edit-tools
Use the tracked tools instead:
  • Write(path, content) — create or overwrite a file
  • Edit(path, old_string, new_string) — modify an existing file

## shell-edit-footer
Do NOT emit echo>/sed -i/tee/cat> commands again. Repeating a shell file-write will terminate this run.

## out-of-scope-write
⛔ You keep trying to write {{target}} via shell, but that file is out of your delegated scope — Write/Edit are blocked for it too, so NO tool can modify it. Stop attempting it. Finish your in-scope work and call done(), listing the out-of-scope files in your summary. Repeating out-of-scope shell writes will terminate this run.
