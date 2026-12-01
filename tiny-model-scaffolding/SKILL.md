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
