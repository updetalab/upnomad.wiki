# Dedicated PostgreSQL VPS Operations (`un db`)

`un db` provisions and manages standalone **PostgreSQL (17/18) + PgBouncer** VPS hosts over SSH (bound strictly to `127.0.0.1` and the Tailscale mesh IP, never `0.0.0.0`), with automated daily `pg_dump` backups and optional S3/Garage/R2 sync via `rclone`.

---

## 1. Bootstrap a Dedicated PostgreSQL VPS (`init-node`)

```bash
# Using a registered VM alias (see `un vm register`):
un db init-node db01 --env staging --default -y

# Or directly with SSH target + S3/Garage backup sync:
un db init-node ubuntu@<DB_IP>:<SSH_PORT> -i ~/.ssh/upnomad_lab \
  --name db-stg \
  --env staging \
  --s3-endpoint http://100.64.0.99:3900 \
  --s3-bucket db-backups \
  --s3-access-key <KEY> \
  --s3-secret-key <SECRET> \
  --default -y
```

What `un db init-node` configures on the VPS:
- Docker Compose stack (`/opt/upnomad/postgres/docker-compose.yml`) with `postgres:17-alpine` (or `--pg-version 18` using PG 18's `/var/lib/postgresql` volume layout, or `--pg-image` such as `pgvector/pgvector:pg18`) and `edoburu/pgbouncer:latest` (`:6432`, `POOL_MODE=transaction`, `AUTH_TYPE=scram-sha-256`).
- `pgbouncer.get_auth()` SQL helper (`AUTH_DBNAME=postgres`) so newly created databases and roles work through PgBouncer immediately without restarting PgBouncer.
- Daily cron backup (`/etc/cron.d/upnomad-postgres-backup`, default `0 2 * * *`) running `/opt/upnomad/postgres/bin/backup.sh`.
- Host entry saved to `~/.config/un/db_hosts.yaml` and `~/.config/un/vms.yaml`.

---

## 2. Daily Database Lifecycle

```bash
# List registered Postgres hosts / switch default host
un db hosts
un db use db-stg

# Create a database + role + built-in extensions (auto-generated password, prints direct & PgBouncer DSNs)
un db create myapp_stg --extensions pg_trgm,uuid-ossp --pooler

# Connect GUI/TUI clients (e.g. sqlit, TablePlus) from a laptop without Tailscale via persistent tunnel:
un tunnel up db db-stg          # forwards 127.0.0.1:16432 -> PgBouncer :6432 (use --direct for :5432)
un tunnel ls
un tunnel rm db-stg

# Optional: save/update the generated DSN directly in Bitwarden Secrets (`bws`)
export BWS_ACCESS_TOKEN=...
export BWS_PROJECT_ID=...
un db create myapp_stg --pooler --bws-key MYAPP_DB_DSN_STG

# List databases, print/rotate DSN, or run SQL queries
un db ls
un db dsn myapp_stg --pooler --rotate-password
un db psql myapp_stg -q "SELECT version();"
un db psql myapp_stg                  # interactive psql shell

# Manual backup, list local backups, restore, and drop
un db backup myapp_stg
un db backups
un db restore myapp_stg 20261223-020000/myapp_stg.dump --create --clean -y
un db drop myapp_stg --force --drop-user -y
```

> Tip: You can bind a default DB host to a cluster context (`un context create myapp --db-host db-stg`) so every `un db` command automatically targets that host when `-c myapp` or that active context is selected.
