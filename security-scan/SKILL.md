---
name: security-scan
description: Run a comprehensive project security scan covering secrets, dependencies/CVEs, auth/authz, injection flaws, unsafe configs, and supply-chain risks with severity-ranked remediations.
triggers: [security scan, vulnerability scan, audit security, check secrets, cve scan, owasp audit]
aliases: [sec-scan, vuln-scan, secscan]
allowed-tools: Read, Grep, Glob, List, Bash
argument-hint: "[path|--secrets|--deps|--full]"
user-invocable: true
---

# Project Security Scan (`/security-scan`)

Perform a thorough, evidence-backed security scan of the repository (or the scope specified in `$ARGUMENTS`) and produce a severity-ranked findings report with concrete remediations.

**Hard Safety Rule**: **NEVER** print, echo, log, or commit raw secret values, API keys, tokens, passwords, or private keys. Always redact matched values (e.g., `ghp_****...****`, `[REDACTED]`), reporting only `file:line` and secret type.

## 1. Secrets & Credential Hygiene
- Search tracked files and configs for hardcoded secrets, tokens, private keys, connection strings with embedded passwords, and committed `.env` files (`.env`, `.env.local`, `*.pem`, `*.key`, `id_rsa`, `service-account*.json`).
- Verify `.gitignore` excludes local secret files, keystores, and credentials.
- Check logs/error handlers for accidental token, cookie, or PII leakage.

## 2. Dependency & Supply-Chain Audit
- Inspect package manifests and lockfiles (`package.json`/`package-lock.json`/`pnpm-lock.yaml`, `requirements.txt`/`pyproject.toml`, `pom.xml`/`build.gradle`, `go.mod`, `Cargo.toml`).
- Run available read-only audit tools when present (e.g., `npm audit --omit=dev`, `pnpm audit`, `pip-audit`, `cargo audit`, `govulncheck`) without mutating lockfiles.
- Flag unpinned dependencies, suspicious postinstall scripts, or outdated high-risk packages.

## 3. Injection, File & Execution Safety
- **SQL / NoSQL Injection**: string-concatenated or interpolated queries instead of parameterized queries/prepared statements.
- **Command Injection**: `exec`, `execSync`, `spawn(..., { shell: true })`, `os.system`, `subprocess(..., shell=True)`, `Runtime.getRuntime().exec` with unsanitized input.
- **XSS / HTML Injection**: `dangerouslySetInnerHTML`, `innerHTML`, unescaped template rendering, unsafe `javascript:` URLs.
- **Path Traversal & Arbitrary File Access**: `path.join`/`path.resolve` with user input lacking canonical root-prefix validation; unsafe archive extraction (Zip Slip).
- **SSRF**: server-side `fetch`/`axios`/`http.get` to user-supplied URLs without host/IP allowlisting and private-network blocking (`127.0.0.1`, `169.254.169.254`, `10.0.0.0/8`).
- **Unsafe Deserialization / Eval**: `eval`, `new Function`, `pickle.loads`, `yaml.load` (without `SafeLoader`), `ObjectInputStream`.

## 4. Authentication, Authorization & Session Security
- Missing auth middleware/guards on sensitive routes or admin/internal endpoints.
- Broken object-level authorization (IDOR) or missing tenant/owner checks on read/write/delete operations.
- Weak JWT handling (`alg: none`, hardcoded/weak signing secrets, missing expiry/audience checks), plaintext/weak password hashing (MD5/SHA1 instead of Argon2/bcrypt/scrypt), insecure cookies (missing `HttpOnly`, `Secure`, `SameSite`).

## 5. Web, Container & Infrastructure Configuration
- Overly permissive CORS (`origin: "*"` with `credentials: true`), missing CSRF protection on cookie-authenticated state-changing endpoints, missing security headers (`CSP`, `HSTS`, `X-Content-Type-Options`, `X-Frame-Options`).
- Debug modes enabled in production configs, verbose stack traces returned to clients, missing rate limiting on auth/public endpoints.
- Dockerfiles running as `root`, copying `.env`/`.git` into images (missing `.dockerignore`), exposing unnecessary ports, or using unpinned `:latest` base images.

## Output Format
1. **Scan Summary**: Scope scanned, tools/checks executed, and counts by severity (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `INFO`).
2. **Findings Table**:
   `| Severity | Category | Location (file:line) | Issue | Remediation |`
3. **Detailed Top Findings** (for every `CRITICAL` and `HIGH` issue):
   - Exact `file:line` and symbol
   - Realistic exploit / impact scenario
   - Concrete code-level fix
4. **Prioritized Fix Checklist**: Ordered top-down by risk so the team can remediate immediately.

## 6. Runtime Policy Tiers (R0-R5)
Mini's fail-closed `SecurityPolicyEngine` classifies operations into six deterministic risk tiers:
- **R0 (Read-Only)**: `Read`, `Grep`, `Glob`, `List`, passive diagnostics — allowed within workspace boundaries.
- **R1 (Local Scoped Compute)**: non-mutating typechecks, linters, dry-run builds.
- **R2 (Workspace Mutation)**: `Edit`, `Write`, local git staging/branching inside workspace.
- **R3 (Environment & Schema Change)**: package installation, dependency upgrades, local database migrations.
- **R4 (Infrastructure & Deployment)**: `docker`, `kubectl`, `helm`, `terraform`, remote `/deploy` providers.
- **R5 (Critical / Destructive)**: production deletion, `DROP DATABASE`/`DROP TABLE`, `chmod 777`, `curl | sh`, credential mutation — fail-closed / explicit human approval required.

## 7. Independent Verification & Untrusted-Content Invariants
- **Untrusted-Content Privilege Lock**: Tool calls originating from `untrusted_content` (fetched web pages, external logs, third-party issue text) are strictly denied for `R2`-`R5` mutations to prevent prompt-injection escalation.
- **Independent Verification (`authorId !== reviewerId`)**: High-assurance completion gates enforce separation between the authoring agent and the independent verification reviewer.
