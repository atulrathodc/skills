---
name: ai-sandbox-and-code-execution
description: Design secure sandboxed execution environments for LLM-generated code and AI agents using microVMs (Firecracker, E2B, Modal), gVisor/rootless containers, egress isolation, cgroups, and artifact extraction.
triggers: [code sandbox, ai sandbox, firecracker, e2b, modal, gvisor, kata containers, untrusted code execution, seccomp, container isolation, code interpreter]
aliases: [ai-sandbox, code-sandbox, agent-sandbox]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# AI Sandbox & Untrusted Code Execution

Never execute LLM-generated code, shell commands, or downloaded packages directly on your host machine or shared production API servers.

## 1. Isolation Tiers (Choose by Threat Model)
- **Tier 1 — Hardware-Virtualized MicroVMs (Recommended for multi-tenant / untrusted code)**: **Firecracker**, **E2B**, **Modal**, **Cloud Hypervisor**, or **Kata Containers** — separate guest kernel per sandbox, ~100–300ms warm-snapshot boot, strong defense against kernel exploits.
- **Tier 2 — User-Space Kernel Containers**: **gVisor (`runsc`)** — intercepts Linux syscalls in user space; strong middle ground on Kubernetes/Cloud Run.
- **Tier 3 — Hardened Rootless Containers (Minimum for single-tenant dev)**: Docker/Podman with `--read-only`, `--cap-drop=ALL`, `--security-opt=no-new-privileges`, custom `seccomp` profile, non-root UID, and `--network=none`. Never mount `/var/run/docker.sock` or host `$HOME`.

## 2. Resource, Network & Secret Controls
- **Strict cgroups & timeouts**: bound wall-clock timeout (e.g. 30–120s), CPU quota, RAM limit (with `--memory-swap` equal to `--memory` to stop swap thrashing), disk quota (tmpfs/overlay cap), and `--pids-limit` (blocks fork bombs).
- **Default-deny egress**: block outbound internet by default; when package install or API access is required, route through an explicit allowlisting HTTP proxy that blocks RFC1918 private IPs, loopback, and cloud metadata (`169.254.169.254`, `metadata.google.internal`).
- **Zero host secrets inside the sandbox**: never inject production DB credentials or cloud IAM tokens into sandbox env vars; broker privileged actions through narrow host-side tools outside the sandbox.

## 3. Clean Artifact Extraction & Lifecycle
- Treat all files produced inside the sandbox as untrusted (validate MIME/size/path traversal before serving or displaying).
- Destroy ephemeral sandboxes immediately on completion or TTL expiry; reuse warm snapshots cleanly without leaking state across users or sessions.

## 4. Verification
- Run adversarial sandbox escape tests: fork bomb (`pids-limit`), memory exhaustion, read-only root write attempt, SSRF probe to `169.254.169.254`, and env-var inspection confirming zero host secrets are visible.

## Related skills
- `docker-multistage-hardening` — hardened container image builds.
- `shell-and-process-safety` — command sanitization and process guardrails.
- `guardrails-and-content-moderation` — pre-execution policy enforcement.
