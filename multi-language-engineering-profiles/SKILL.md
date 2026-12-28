---
name: multi-language-engineering-profiles
description: Multi-language engineering profiles, idiomatic rules, compiler repair mappings, idiomatic review thresholds, and app-type starter blueprints across 13 full language profiles and 27 fallback toolchains in Mini (`src/languages/languageProfile.ts`).
aliases: [language-profiles, language-idioms, app-type-guidance]
triggers: [language profile, idiomatic patterns, compiler repair patterns, detectLanguageFromFiles, getAppTypeGuidance]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# Multi-Language Engineering Profiles (`src/languages/languageProfile.ts`)

Mini adapts its planning, toolchain selection, compiler-error repair, and idiomatic code review to the target repository's native ecosystem rather than applying one language's idioms universally.

## 1. Seven-Phase Multi-Language Protocol
1. **Detection (`detectLanguageFromFiles`)**: Scores file extensions (`+1` per source file) and canonical build manifests (`+5` per manifest such as `Cargo.toml`, `go.mod`, `pyproject.toml`, `package.json`, `pom.xml`, `CMakeLists.txt`, `*.csproj`, `build.gradle.kts`, `Package.swift`, `build.zig`, `composer.json`, `Gemfile`, `mix.exs`, `stack.yaml`, `build.sbt`, `pubspec.yaml`).
2. **Profile Resolution (`getLanguageProfile` / `resolveLanguageProfile`)**: Resolves 60+ language aliases (`golang` -> `go`, `js`/`nodejs`/`deno` -> `typescript`, `c++`/`c` -> `cpp`, `dotnet`/`c#` -> `csharp`, etc.) into one of **15 full `LanguageProfile` entries** (`rust`, `go`, `python`, `typescript`, `java`, `cpp`, `csharp`, `kotlin`, `swift`, `zig`, `php`, `ruby`, `elixir`, `haskell`, `scala`, `dart`) or synthesizes a smart fallback from **27 `FALLBACK_TOOLS` ecosystems** (`groovy`, `fsharp`, `erlang`, `ocaml`, `elm`, `clojure`, `crystal`, `julia`, `r`, `perl`, `lua`, `nim`, `d`, `ada`, `fortran`, `cobol`, `pascal`, `bash`, `powershell`, `sql`, `solidity`, `objc`, `asm`, `prolog`, `lisp`, `gdscript`, `haxe`).
3. **Idiomatic Planning (`getIdiomPrompt`)**: Injects `prefer`, `avoid`, `naming`, `errorHandling`, `concurrency`, `modules`, and `visibility` conventions before code generation.
4. **Toolchain Selection (`getToolchain`)**: Maps `packageManager`, `build`, `check`, `test`, `format`, `lint`, `docs`, `install`, and `run` commands natively.
5. **Compiler Diagnostic Repair (`getRepairPatterns` / `getRepairPrompt`)**: Matches live compiler errors (Rust borrow checker `borrow of moved value`, TypeScript `TS2304`/`TS2322`/`TS18046`, Go `no new variables on left side of :=`, Java `unreported exception`, C++ `undefined reference to`, Swift optional unwrapping, Elixir pattern match clauses, Haskell `Couldn't match expected type`, etc.) to deterministic fixes, backed by `getUniversalRepairPatterns()` (`io`, `permissions`, `resources`, `network`).
6. **Idiomatic Review (`getReviewDimensions` / `getReviewPrompt`)**: Evaluates language-specific review dimensions against numeric pass thresholds (`0–100`, e.g. Rust `Unsafe Usage >= 80`, `Ownership & Borrowing >= 70`; TypeScript `Type Safety >= 70`; Kotlin/Swift/Scala/Dart `Null/Optional Safety >= 70`).
7. **Application-Type Starter Blueprints (`detectAppType` / `getAppTypeGuidance`)**: Classifies tasks into `rest-api`, `web-server`, `cli`, or `simple-program` (preventing "write a hello world program" from hallucinating layered `Controller`/`Service`/`DTO` skeletons) and emits complete single-write framework guidance (e.g. Rust `axum` / `clap`).

## app-type-guidance
You are building a **{{appType}}** using **{{framework}}**. This is a COMPLETE REWRITE of the target file(s).

**CRITICAL RULES:**
1. Use write_file ONLY. Do NOT use edit_file — the existing code is wrong.
2. Write the COMPLETE file content in ONE write_file call.
3. Do NOT call run_command — it will be blocked.
4. Do NOT re-read the file after writing — call done().

**Framework:** {{framework}}

**Add to {{buildFile}}:**
```toml
{{dependency}}
```

**Required imports:**
```rust
{{imports}}
```

**Starter code (write_file with this EXACT pattern):**
```rust
{{starterCode}}
```

Call write_file NOW with the complete file content. Do NOT explain or analyze. Do NOT use edit_file. Do NOT call run_command. Just write_file.

## idiom-prompt
**Prefer:**
{{preferList}}

**Avoid:**
{{avoidList}}

**Naming:** {{naming}}
**Error Handling:** {{errorHandling}}
**Concurrency:** {{concurrency}}
**Modules:** {{modules}}
**Visibility:** {{visibility}}

## repair-prompt
Matched diagnostics:
{{matchedList}}

## review-prompt
Review dimensions:
{{dimensionsList}}

Score each dimension 0-100. Mark passed if score >= threshold.
Reject code that violates language idioms (see Idioms section).
