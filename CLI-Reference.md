# CLI Command Reference

## Global Flags & Environment Overrides

- `-c, --context <name>`: override the active context for a single command (`all` clears filters).
- Environment variables:
  - `UN_CONFIG_DIR`: override `~/.config/un`
  - `UN_CONTEXT`: override active context name
  - `UN_DB_HOST`: override default `un db` host
  - `TS_AUTHKEY`: Tailscale reusable pre-authorized auth key
  - `NOMAD_ADDR`, `NOMAD_TOKEN`, `NOMAD_CACERT`: fallback Nomad connection vars when no context is active

---

## `un vm` — Raw VPS / VM Inventory & SSH Prep

```bash
un vm register <name> <user@host[:port]> [-i key] [--role stock|master|worker|db] [--env ...] [--region ...] [--copy-id]
un vm ls [--role stock|master|worker|db] [--json]
un vm ssh <vm_alias_or_target> [-- <cmd>]
un vm rm <name> [-y]
```

> When `-p` / `:PORT` is omitted, `un` leaves the port unset so OpenSSH honors `~/.ssh/config` host aliases. When `-i` is omitted, `un` inherits the active context's `ssh.key_path` (then falls back to `~/.ssh/id_ed25519` or `~/.ssh/id_rsa`).

---

## `un context` — Cluster & Project Contexts

```bash
un context                         # show active context and source
un context current --short         # print active context name only
un context ls [--json]             # list all saved contexts
un context create <name> [flags]   # create or update a context (--ssh, --address, --db-host, --tailscale-key, --use)
un context use <name>              # switch active context (`all` resets)
un context unset                   # reset active context to `all`
un context rm <name>               # delete a saved context
```

---

## `un master` & `un worker` — Cluster Provisioning

```bash
un master init <user@host[:port]|vm_alias> [-i key] [--name master-01] [--datacenter lab] [--mesh tailscale|none] [--dry-run]
un master ls [--json]
un worker add <user@host[:port]|vm_alias> [--name worker-01] [--env staging] [--region nat-lab] [--dry-run]
```

---

## `un machine` — Live Nomad Worker Lifecycle

```bash
un machine ls [--json]                         # list live Nomad worker (client) nodes
un machine drain <node> [--deadline 2m] [-y]   # drain workloads off a worker
un machine ready <node>                        # re-enable scheduling on a worker
un machine rm <node> [--ssh ...] [-y]          # drain, uninstall Nomad on VPS, purge from Master
```

---

## `un cluster`, `un status`, `un ls`

```bash
un status [--json]            # show leader, server members, ready worker count, and job count
un ls [--json]                # list Nomad jobs
un cluster destroy [-y]       # uninstall Nomad on all context workers + Master & clean local PKI/context
```

---

## `un db` — Dedicated PostgreSQL VPS Hosts & Databases

```bash
un db hosts [--json]
un db use <host>
un db rm <host> [-y]
un db init-node <user@host[:port]|vm_alias> [flags]
un db ls [--host <h>] [--json]
un db create <db_name> [--extensions pgvector,pg_trgm] [--pooler] [--bws-key KEY] [--json]
un db drop <db_name> [--force] [--drop-user] [-y]
un db dsn <db_name> [--pooler] [--rotate-password] [--bws-key KEY] [--json]
un db psql [db_name] [-q "SELECT 1;"]
un db backup [db_name] [--local-only] [--json]
un db backups [--host <h>] [--json]
un db restore <db_name> <backup_file_or_s3_path> [--create] [--clean] [-y]
```
