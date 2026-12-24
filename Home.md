# `upnomad` Wiki

Welcome to the **`upnomad` (`un`)** documentation wiki — a single Go binary to operate your HashiCorp Nomad stack and dedicated PostgreSQL VPS hosts with ease.

## Guides

1. **[SSH Pre-Config](SSH-Pre-Config)** — Register VMs (`un vm register --copy-id`), copy SSH keys, and verify passwordless `sudo` on fresh VPS nodes (including custom NAT SSH ports).
2. **[NAT 1 GB Lab Walkthrough (`v0.0.1`)](NAT-1GB-Lab-Walkthrough)** — End-to-end guide to turn two 1 GB / 1 Core NAT VPSes into a Nomad Master + Worker cluster over Tailscale mesh and mTLS, plus clean teardown (`un worker rm` / `un cluster destroy`).
3. **[Dedicated PostgreSQL (`un db`)](Database-Operations)** — Bootstrap a dedicated Postgres 17/18 + PgBouncer VPS over Tailscale, create databases/roles, rotate DSNs, tunnel locally (`un tunnel up db`), and run local + S3/`rclone` backups.
4. **[Files & State Reference](Files-and-State)** — Complete list of local files under `~/.config/un/` (`contexts.yaml`, `vms.yaml`, `db_hosts.yaml`, `tunnels.yaml`, `clusters/<ctx>/`) and remote VPS paths.
5. **[CLI Command Reference](CLI-Reference)** — Full command reference (`vm`, `context`, `master`, `worker`, `machine`, `cluster`, `db`, `tunnel`, `status`, `ls`, `ps`, `inspect`, `logs`, `exec`, `ui`, `init`, `deploy`, `scale`, `restart`, `rollback`, `stop`, `caddy`, `doctor`, `backup`, `restore`, `mcp`) and environment overrides.
6. **[AI Agent Guide](AI-Agent-Guide)** — Machine-oriented playbook (`un mcp` stdio server for `kilo-cli`, `--json`, `--dry-run`, `UN_CONFIG_DIR`, `un.yaml` field contract, and secret-safety rules) for LLM coding agents.

---

## Mental Model (Command Separation)

| Command Group | Scope | Backing State |
| :--- | :--- | :--- |
| `un vm` | Raw VPS/VM SSH inventory & live role probing (`register`, `ls`, `set`, `sync`, `rm`, `ssh`) | `~/.config/un/vms.yaml` |
| `un context` | Saved Nomad cluster profiles, credentials, and default keys (`create`, `use`, `ls`, `rm`) | `~/.config/un/contexts.yaml` |
| `un master` | Nomad control-plane servers (`init`, `ls`, `enable-worker`, `disable-worker`) | Nomad `/v1/agent/members` + `contexts.yaml` |
| `un worker` | Nomad worker nodes (`add`, `ls`, `drain`, `ready`, `rm`) | Nomad `/v1/nodes` + `vms.yaml` |
| `un machine` | Combined cluster view across Masters and Workers (`ls`) | Nomad `/v1/agent/members` + `/v1/nodes` |
| `un cluster` | Cluster-wide lifecycle (`destroy`) | `contexts.yaml` + `vms.yaml` + PKI |
| `un db` | Dedicated PostgreSQL + PgBouncer VPS hosts & databases | `~/.config/un/db_hosts.yaml` |
| `un tunnel` | Persistent background SSH tunnels for DB & Nomad Web UI (`up`, `ls`, `rm`) | `~/.config/un/tunnels.yaml` |
| `un ls` / `ps` / `inspect` / `logs` / `exec` / `ui` | Job & allocation inspection, container log streaming/exec, context filtering, and authenticated Nomad Web UI proxy | Nomad HTTP API (`:4646` via SSH tunnel) |
| `un init` / `deploy` / `scale` / `restart` / `rollback` / `stop` / `caddy` | Declarative `un.yaml` → Nomad HCL deployment, secrets (`env_vars`/`.env`/`bws`), job lifecycle, and Caddy ingress sync | `un.yaml` + Nomad `/v1/jobs` |
| `un doctor` / `backup` / `restore` | Cluster health audit (mTLS certs, quorum, node RAM/disk, ingress) and encrypted Raft/PKI/volume disaster recovery | Nomad `/v1/operator/*` + PKI + SSH |

---

## Core Concepts in `upnomad`

- **Nomad Server (Master):** Stores cluster state, runs the scheduler, exposes HTTPS API (`:4646`) and RPC (`:4647`). Kept server-only (`client.enabled = false`) on 1 GB VPSes (~80–150 MB RAM), with `--with-worker` / `enable-worker` available when RAM >= 1800 MB (`--force` to override).
- **Nomad Client (Worker):** Runs Docker containers and dials **outbound** to the Master on port `4647`. Because workers dial outbound, workers behind NAT can still join seamlessly.
- **Built-in mTLS PKI:** `un` generates a cluster CA (`ca.pem`) plus server and per-worker client certificates (`crypto/x509`) locally under `~/.config/un/clusters/<name>/pki/`.
- **Automatic SSH Tunnel:** Port `4646` stays off the public internet; `un` opens an ephemeral SSH tunnel on demand when you run `un status`, `un master ls`, `un machine ls`, or `un ls`.
