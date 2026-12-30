---
name: google-colab-mcp-and-api
description: Use Google Colab as a headless cloud execution sandbox and GPU/TPU compute platform via the Hosted Colab MCP Server (https://colaboratory.googleapis.com/mcp) and Google Colab REST API (colaboratory.googleapis.com/v1beta) to check subscription tiers, inspect runtime specs, manage runtime assignments, run stateful Python sessions, transfer datasets, and build/execute .ipynb notebooks remotely.
aliases: [colab, colab-mcp, colab-api, google-colab, colaboratory]
triggers: [google colab, colab mcp, colab api, colaboratory.googleapis.com, v1beta.runtimes, colab runtime, colab gpu, colab tpu, colab notebook, X-Colab-Runtime-Proxy-Token]
allowed-tools: colab_sandbox, Read, Write, Edit, Grep, Glob, Bash
---

# Google Colab — Hosted MCP Server & REST API (`v1beta`) Integration

Mini integrates **both** official Google Colaboratory cloud compute surfaces so coding agents, scripts, and CI/CD pipelines can execute Python workloads and `.ipynb` notebooks on remote CPUs, GPUs (`T4`, `L4`, `A100`, `H100`), and TPUs (`V5E1`, `V6E1`) without opening a browser:

1. **Hosted Colab MCP Server (`https://colaboratory.googleapis.com/mcp`)** — Streamable HTTP (`2025-03-26`) MCP endpoint exposing 10 stateful cloud sandbox tools (`get_subscription`, `list_runtime_specs`, `list_runtimes`, `get_runtime`, `create_runtime`, `delete_runtime`, `create_session`, `list_sessions`, `delete_session`, `execute_code`).
2. **Google Colab REST API (`https://colaboratory.googleapis.com/v1beta`)** — Programmatic REST API (`v1beta.subscription`, `v1beta.runtimespecs`, `v1beta.runtimes`, `v1beta.operations`) plus direct Jupyter runtime proxy transfers via `X-Colab-Runtime-Proxy-Token`.

## 1. Authentication (OAuth 2.0 Scope `https://www.googleapis.com/auth/colaboratory`)

Mini resolves credentials automatically in priority order:
1. `COLAB_ACCESS_TOKEN` (or `MINI_COLAB_ACCESS_TOKEN` / `GOOGLE_COLAB_TOKEN`)
2. `COLAB_REFRESH_TOKEN` + `COLAB_CLIENT_ID` (+ optional `COLAB_CLIENT_SECRET`)
3. Stored OAuth 2.0 PKCE credentials in `~/.mini/colab-auth.json` (`mini colab auth login --client-secrets-file client_secret.json`)
4. Google Application Default Credentials (`authorized_user` or `service_account` JSON)
5. `gcloud` CLI:
   ```bash
   gcloud auth application-default login \
     --scopes=openid,https://www.googleapis.com/auth/userinfo.email,https://www.googleapis.com/auth/cloud-platform,https://www.googleapis.com/auth/colaboratory
   ```
Optional quota project attribution header (`X-Goog-User-Project`) is populated from `COLAB_PROJECT_ID` or `GOOGLE_CLOUD_PROJECT`.

## 2. Using the Built-in `colab_sandbox` Agent Tool

Call `colab_sandbox(action, ...)` directly from any Mini agent turn:
- **Eligibility & Specs**: `colab_sandbox({ action: "subscription" })`, `colab_sandbox({ action: "list_specs" })`
- **Runtimes (`v1beta.runtimes`)**: `colab_sandbox({ action: "list_runtimes" })`, `colab_sandbox({ action: "create_runtime", variant: "gpu", accelerator: "T4" })` (reuses active matching runtimes by default), `colab_sandbox({ action: "delete_runtime", runtime: "runtimes/<id>" })`
- **Sessions & Resumable Execution**: `colab_sandbox({ action: "create_session", runtime: "runtimes/<id>" })`, `colab_sandbox({ action: "execute_code", session: "runtimes/<id>/sessions/<sid>", code: "..." })`
- **File Transfers (`X-Colab-Runtime-Proxy-Token`)**: `upload_file`, `download_file`, `list_files`
- **Remote `.ipynb` Notebooks**: `build_notebook` and `run_notebook` (executes cells sequentially on Colab and writes real Jupyter `outputs` and `execution_count` back to the `.ipynb`).

## 3. CLI & Hosted MCP Configuration

- Register Hosted Colab MCP (`colab_*` tools): `mini mcp add-colab -s user --project-id <gcp-project>` or `MINI_COLAB_MCP=1`
- Direct CLI / CI (`--json` on every subcommand):
  - `mini colab subscription --json`
  - `mini colab specs --eligible --json`
  - `mini colab runtimes create --accelerator T4 --reuse --json`
  - `mini colab exec -c "import torch; print(torch.cuda.is_available())" --accelerator T4`
  - `mini colab notebook run notebooks/train.ipynb --accelerator A100 --json`

## colab-system-playbook
- **Reuse Active Runtimes First**: Always check `colab_sandbox(action: 'list_runtimes')` (or `colab_list_runtimes`) before `create_runtime` — runtime assignment is slow and quota-limited; isolate state via `create_session` instead of spinning up extra VMs.
- **Check Eligibility Before Provisioning**: Query `subscription` (`v1beta/subscription`) and `list_specs` (`v1beta/runtimespecs`) to pick an `eligible: true` CPU/GPU/TPU (`T4`, `L4`, `A100`, `H100`, `V5E1`, `V6E1`) spec.
- **Strict Session vs Runtime Target**: In `execute_code`, pass EITHER `session` (`runtimes/{id}/sessions/{sid}`, preferred for stateful multi-cell runs with resumable `execution_id` UUIDs) OR `runtime`, never both.
- **Out-of-Band File Transfers**: Transfer datasets and artifacts via `upload_file` / `download_file` (`X-Colab-Runtime-Proxy-Token` over `connectionInfo.url`), never base64 blobs inside Python source strings.
- **Executable `.ipynb` Notebooks**: Use `build_notebook` and `run_notebook` to author `nbformat` v4.5 notebooks and populate real kernel `outputs` and `execution_count` remotely. For large multi-cell notebooks (>120 lines), write a `# %%` / `# %% [markdown]` `.py` file via `Write` first and pass `script_path` to `run_notebook` (or append cells incrementally with `cell_ops`) so you never hit per-turn JSON output token limits.
- **Conserve User Quotas**: Do not call `delete_runtime` unless the user explicitly asks or active-runtime quota is full; close temporary kernel sessions with `delete_session` instead.
