# AI Agent Guide (`upnomad` / `un`)

> Machine-oriented operational playbook for LLM / AI coding agents (Antigravity, Claude Code, Codex, Cursor, CI bots) operating HashiCorp Nomad or PostgreSQL VPS infrastructure through `un`.

*(This page mirrors the repository's [`AGENTS.md`](https://github.com/updetalab/upnomad/blob/main/AGENTS.md) and [`llms.txt`](https://github.com/updetalab/upnomad/blob/main/llms.txt).)*

---

## 1. Golden Rules for Autonomous Agents

1. **Read via `--json` first:**
   Every inventory, inspection, health, DB, and tunnel command supports `--json` for structured parsing without brittle table regexes:
   - Cluster state: `un context ls --json`, `un status --json`, `un machine ls --json`, `un master ls --json`, `un worker ls --json`, `un doctor --json`
   - Workloads: `un ls --json`, `un ps --json`, `un inspect <job> --json`
   - Hosts & Tunnels: `un vm ls --json`, `un tunnel ls --json`
   - Databases & Ingress: `un db hosts --json`, `un db ls --json`, `un db backups --json`, `un caddy status --json`
2. **Preview before every mutation:**
   - Provisioning: `un master init ... --dry-run`, `un master join ... --dry-run`, `un worker add ... --dry-run`, `un master preflight <vm> --json`
   - Deployment: `un deploy --render-only` (secrets redacted by default) followed by `un deploy --dry-run`
   - Ingress & Recovery: `un caddy sync --vm <alias> --dry-run`, `un backup --dry-run`, `un restore <bundle> --dry-run`
3. **Require confirmation / explicit intent before `-y`:**
   Never run `un stop -y`, `un worker rm -y`, `un cluster destroy -y`, `un restore -y`, or `un caddy sync -y` autonomously unless the user explicitly requested that mutation.
4. **Keep secrets out of context windows & Nomad job history:**
   - Never pass `--show-secrets` unless explicitly debugging locally.
   - Use `secrets_mode: nomad-var` (`--secrets-mode nomad-var`) in `un.yaml` so `.env` / `bws` secrets are stored in Nomad Variables (`nomad/jobs/<job>`) and read at runtime via `template`.
   - Never print contents of `token`, `*-key.pem`, `.nomad-tokens.yml`, or plaintext DSNs unless requested by the user.
5. **Avoid blocking shells unintentionally:**
   - Do not run `un logs <job> -f` or `un ui` in a synchronous shell step; use `un logs <job> -n 100` (auto-falls back to `stderr` if `stdout` is empty).
   - Isolate automated CLI experiments with `UN_CONFIG_DIR=/tmp/...`.

---

## 2. Standard Agent Workflows

### A. Inspect Cluster Health & Running Workloads
```bash
un context current --short
un doctor --json
un machine ls --json
un ps --json
un logs <job> -n 100
```

### B. Deploy a Service Safely via `un.yaml`
```bash
un init --name my-api --image ghcr.io/org/my-api:v1 --port 3000 --domain api.example.com
un deploy --render-only --secrets-mode nomad-var
un deploy --dry-run
un deploy --secrets-mode nomad-var -y   # waits for deployment health checks (`--wait=true`)
```

### C. Inspect / Provision Database & Tunnel
```bash
un db hosts --json
un db ls --json
un db create app_stg --extensions pg_trgm,uuid-ossp --pooler --bws-key APP_DB_DSN --json
un tunnel up db --port 16432
```

---

## 3. `un.yaml` Field Contract

| Field | Type / Values | Default / Notes |
| :--- | :--- | :--- |
| `name` | `^[a-z0-9][a-z0-9-]{0,62}$` | Required (`un init` derives from cwd) |
| `project` | string | Sets `meta.project` for `un ls`/`un ps --project` |
| `datacenter` | string | Inherits active context or `"lab"` |
| `type` | `service \| batch \| system` | `"service"` |
| `image` | Docker image reference | Required |
| `replicas` | int (`>= 0`) | `1` |
| `port` / `static_port` | `0..65535` / bool | `port: 0` omits network/service blocks |
| `network` | `default \| mesh` | `"mesh"` adds `host_network = "mesh"` |
| `domains` | list of hostnames | Adds `host=<domain>` tags (`provider = "nomad"`) |
| `volumes` | list `{name, source, type, destination, read_only}` | Compiles Nomad `volume` + `volume_mount` |
| `placement` | `{env, region, node, spread}` | `spread: node\|region\|dc\|<attr>` |
| `health` | `{path, interval, timeout}` | HTTP check on `port "http"` |
| `update` | `{max_parallel, min_healthy_time, healthy_deadline, auto_revert}` | `auto_revert: true` |
| `prestart` | `{image, command, args, sidecar, env_vars}` | Nomad `lifecycle { hook = "prestart" }` |
| `secrets_mode` | `env \| nomad-var` | `"nomad-var"` keeps secrets out of HCL/Raft job spec |
| `env_vars` / `env_file` / `bws` | map / path(s) / `{project_id, secrets}` | Precedence: `env_vars < env_file < bws` |

---

## 4. Native MCP Server (`un mcp`) for `kilo-cli` & AI Clients

Instead of wrapping CLI commands through shell prompts, `un` ships a built-in Model Context Protocol (`stdio`) server via **`un mcp`**.

### Client Setup

**Standard `mcpServers` JSON (Claude Desktop / Cursor / generic clients):**
```json
{
  "mcpServers": {
    "upnomad": {
      "command": "un",
      "args": ["mcp"]
    }
  }
}
```

**`kilo-cli` (`~/.config/kilo/kilo.jsonc` or per-project `.kilo/kilo.jsonc`):**
```jsonc
{
  "mcp": {
    "upnomad": {
      "type": "local",
      "command": ["/path/to/un", "mcp"],
      "environment": {
        "BWS_ACCESS_TOKEN": "<your_bws_machine_account_token>"
      },
      "enabled": true
    }
  }
}
```

Use `["un", "mcp", "--read-only"]` (or `UN_MCP_READ_ONLY=1`) to restrict agents strictly to inspection and `deploy_plan`.

### Key MCP Tools Exposed
- **Read & Audit:** `context_ls`, `vm_ls`, `status`, `machine_ls`, `doctor`, `job_ls`, `ps`, `inspect`, `logs`, `caddy_status`, `caddy_snippet`, `db_hosts`, `db_ls`, `db_backups`, `tunnel_ls`, `deploy_plan`
- **Database + BWS (secret-redacted by default):**
  - `db_create` (`name`, `host`, `extensions`, `pooler=true`, `bws_key`, `bws_project_id`, `reveal_dsn=false`): creates DB + role on Postgres VPS and writes the DSN straight into Bitwarden Secrets (`***STORED_IN_BWS***` returned to LLM unless `reveal_dsn: true`).
  - `db_dsn_sync_bws` (`database`, `bws_key`, `host`, `pooler=true`, `rotate_password=true`): rotates role password and updates BWS secret cleanly.
  - `db_backup`
- **Inventory & Deploy Lifecycle:** `vm_rename`, `deploy_apply`, `job_scale`, `job_restart`, `job_rollback` *(destructive teardown commands `cluster destroy`, `worker rm`, `db drop`, `restore` are intentionally omitted from MCP).*

---

## 5. Multi-Project `BWS_PROJECT_ID` Configuration

When operating multiple repositories that each map to their own Bitwarden Secrets Manager project UUID (`BWS_PROJECT_ID`):

1. **Option 1 — Global `BWS_ACCESS_TOKEN` + Per-Project `bws_project_id` *(Recommended)*:**
   - Configure only `BWS_ACCESS_TOKEN` in `~/.config/kilo/kilo.jsonc` (using a Machine Account granted access to all target BWS projects; omit `BWS_PROJECT_ID` or leave it as a fallback).
   - Declare each repo's `bws_project_id` in its project rules (`AGENTS.md` / `.kilo/rules.md`) so the agent passes `bws_project_id` explicitly when calling `db_create`, `db_dsn_sync_bws`, `deploy_plan`, or `deploy_apply`.
   - In `un.yaml`, set `bws.project_id` directly inside the manifest:
     ```yaml
     bws:
       project_id: "<project-bws-uuid>"
       secrets:
         DATABASE_URL: APP_DB_DSN_PROD
     ```
2. **Option 2 — Per-Workspace `.kilo/kilo.jsonc` Override *(Strict Token Isolation)*:**
   - Add a workspace-local `.kilo/kilo.jsonc` inside each repository setting project-specific `BWS_ACCESS_TOKEN` and `BWS_PROJECT_ID` under `mcp.upnomad.environment`.

---

## 6. Recommended System & Task Prompts (`kilo-cli`)

### System Prompt / Project Rules *(configure once globally or per repo)*

```text
You are connected to the `upnomad` (`un mcp`) MCP server.

Mandatory operational rules:
1. Always inspect cluster status, nodes, logs, and health using read-only tools (`status`, `doctor`, `machine_ls`, `job_ls`, `ps`, `inspect`, `logs`) first.
2. Before calling `deploy_apply`, always run `deploy_plan` (`dry_run: true`) and show the plan summary to the user for confirmation.
3. For PostgreSQL databases (`db_create`, `db_dsn_sync_bws`), always enable PgBouncer (`pooler: true`), store the DSN directly in Bitwarden Secrets (`bws_key`), and keep `reveal_dsn: false` so credentials never leak into chat history.
4. Use `secrets_mode: "nomad-var"` during deployment whenever the manifest uses secrets.
5. Never ask the user to paste or guess credentials manually when they can be synced via `bws_key`.
```

### Ready-to-Use Task Prompts

**A. Provision Staging & Production DBs and Store DSNs in BWS:**
```text
First check available database hosts via `db_hosts`.
Then:
1. Create database `<app_name>_stg` on the staging DB host with extensions `pg_trgm,uuid-ossp`, `pooler: true`, and store its DSN in BWS key `<APP_NAME>_DB_DSN_STG` (using `bws_project_id: "<STAGING_OR_PROJECT_BWS_UUID>"`).
2. Create database `<app_name>_prod` on the production DB host with extensions `pg_trgm,uuid-ossp`, `pooler: true`, and store its DSN in BWS key `<APP_NAME>_DB_DSN_PROD` (using `bws_project_id: "<PROD_OR_PROJECT_BWS_UUID>"`).
3. Keep `reveal_dsn: false` and report only host, port, database name, user, and `bws_action`.
```
*(If both staging and production databases live on the same DB host alias, e.g. `db-stg`, specify that host name explicitly.)*

**B. Rotate Database Password & Sync BWS Secret:**
```text
Rotate the password for database `<db_name>` on host `<host_alias>` using `db_dsn_sync_bws` with `pooler: true`, `rotate_password: true`, `reveal_dsn: false`, `bws_project_id: "<BWS_UUID>"`, and update BWS key `<BWS_KEY>`.
```

**C. Cluster Health Audit & Error Investigation:**
```text
Run `doctor` and `ps` on context `<context_name>`. If any job shows frequent restarts or errors, inspect its last 100 log lines with `logs` and summarize the root cause.
```

**D. Plan & Deploy from `un.yaml`:**
```text
Run `deploy_plan` for `un.yaml` in the current directory with `secrets_mode: "nomad-var"`. Present the plan output and wait for my confirmation before calling `deploy_apply`.
```
