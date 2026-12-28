---
name: tiny-model-scaffolding
description: Minimal single-file starter templates and verify commands used when tiny local models need a concrete scaffold to fill in for greenfield single-file tasks.
aliases: [tiny-scaffold, starter-skeletons]
triggers: [tiny model, starter skeleton, single file scaffold]
allowed-tools: Write, Edit, Bash
---

# Tiny Model Starter Skeletons

Each fenced block below defines a starter template for a language (`ext`, `verify`, and body with `{{CLASS}}` placeholder). Users can override or extend this skill in `.claude/skills/tiny-model-scaffolding/SKILL.md` to add any language.

## java
- ext: .java
- verify: javac {{FILE}}
```template
import java.util.*;

public class {{CLASS}} {
  public static void main(String[] args) {
    // TODO: implement the task here
  }
}
```

## python
- ext: .py
- verify: python3 {{FILE}}
```template
def main():
    # TODO: implement the task here
    pass

if __name__ == "__main__":
    main()
```

## javascript
- ext: .js
- verify: node {{FILE}}
```template
function main() {
  // TODO: implement the task here
}

main();
```

## typescript
- ext: .ts
- verify: npx tsc --noEmit {{FILE}}
```template
function main(): void {
  // TODO: implement the task here
}

main();
```

## go
- ext: .go
- verify: go run {{FILE}}
```template
package main

import "fmt"

func main() {
	fmt.Println("TODO: implement the task here")
}
```

## tiny-worker-job-header
The plan is decided for you. Do NOT explore, list, glob, grep, or search — the file and structure are given. Do exactly this:
1. Write '{{file}}' at the workspace root with this structure (replace the TODO with the real logic):
~~~
{{skeleton}}
~~~
2. Run '{{verify}}' to verify it.
3. Only if it passes, call done().
Never guess a path — the file goes at the root ".". Never done() without running the verify command.

## tiny-verbatim-write
Write `{{path}}` directly with the complete implementation matching the specification. Do not emit placeholder TODOs or shell redirections.

## tiny-verbatim-edit
Apply a single exact `Edit(path, old_string, new_string)` on `{{path}}` using verbatim surrounding lines from the file.

## tiny-edit-write
Apply this exact file write, then call done().
File: {{target}}

Write this content VERBATIM (replace the whole file):
```
{{content}}
```
Do not reformat, reindent, or "improve" it — the bytes must match.

## tiny-edit-replace
Apply this exact edit, then call done().
File: {{target}}

Find this text:
```
{{oldString}}
```

and replace it with EXACTLY this:
```
{{newString}}
```
Read the file to locate it, make the replacement ONCE, and do not change anything else.
