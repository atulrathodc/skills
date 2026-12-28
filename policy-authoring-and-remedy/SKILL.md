---
name: policy-authoring-and-remedy
description: Diagnose and remediate Mini runtime policy blocks (~/.mini/config.yaml, permissions.yaml, policies/*.yaml, profiles/*.yaml) while preserving ceiling vs posture invariants.
aliases: [mini-policy, policy-remedy]
triggers: [/policy, mini runtime permissions, policy blocked, no_opinion, role_not_permitted]
allowed-tools: Read, Grep, Glob, Bash
argument-hint: "[operation|error-code]"
---

# Mini Runtime Policy Authoring & Remediation (`/policy`)

## 1. Ceiling (`global`) vs Posture (`profile`) Architecture
- **`global` layer** holds hard `never`/`deny` ceilings (e.g., blocking credential exfiltration or self-modification of `~/.mini/policies/`).
- **`profile` layer** (`development`, `testing`, `locked`, `autonomous`) holds `ask`/`allow` posture — `--profile autonomous` suppresses interactive prompts without ever raising the `global` security ceiling.

## 2. Two Load-Bearing YAML Authoring Rules (`src/policy/defaults.ts`)
1. **Never set a layer-wide `default: deny` in one file**: Cross-layer join uses minimum rank (`deny < ask < allow`), so a `default: deny` in one layer vetoes `allow` rules in every other layer (unlisted operations already fail closed via `no_opinion`).
2. **Within a single file, first matching rule wins**: Place narrow scoped `allow` rules *above* broader catch-all `deny`/`ask` rules.

## 3. Diagnostic CLI Commands (Self-Edit Lock)
Mini's own tools are strictly forbidden from writing `~/.mini/{config,permissions}.yaml`, `policies/`, or `profiles/`. Guide the user with `mini runtime status`, `mini runtime validate`, `mini runtime permissions <op>`, and `mini runtime profile`.

## 4. Operations Catalog, Protected Self-Auth Paths & CLI (`src/policy/*`)
- **Gateable Operation IDs (`src/policy/operations.ts` & `schema.ts`)**: Every filesystem, terminal, browser, mobile, database, network, and remote SSH tool maps to a canonical `operation` + `runtime` tuple validated by `schema.ts`.
- **Self-Authorization Protected Paths (`src/policy/protected.ts`)**: Hard-blocks agent reads/writes against Mini's own policy YAML files, `~/.config/mini/.env`, `.git/hooks`, and global credential stores (`isProtectedPath`) before workspace path normalization runs — preventing an agent from elevating its own ceiling.
- **Capability Upgrades & Audit Sink (`src/policy/upgrade.ts`, `audit.ts`, `cli.ts`)**:
  - `audit.ts` records both the pre-execution authorization verdict and post-execution outcome (`ok`/`error`, `durationMs`).
  - `cli.ts` (`mini runtime status | check | policy | audit`) inspects effective ceiling vs profile posture, diagnoses `PolicyBlockedNotice` remedies, and previews capability upgrade diffs (`upgrade.ts`).
