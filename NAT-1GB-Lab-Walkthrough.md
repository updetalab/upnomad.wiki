# NAT 1 GB Lab Walkthrough (`v0.0.1`)

This guide walks through turning **two 1 GB RAM / 1 Core NAT VPSes** (worst-case hardware) into a working **Nomad Master + Nomad Worker** cluster using `upnomad`.

## Prerequisites

1. **Completed [SSH Pre-Config](SSH-Pre-Config)** on both VPSes (`BatchMode=yes` + `sudo -n true` passes).
2. **Go toolchain (`1.24+`)** on your laptop, or binary built from [github.com/updetalab/upnomad](https://github.com/updetalab/upnomad):
   ```bash
   go install github.com/updetalab/upnomad/cmd/un@latest
   ```
3. **One reusable Tailscale Auth Key** (needed when **both** Master and Worker are behind NAT without dedicated public IPs):
   1. Sign up or log in to the **[Tailscale Admin Console](https://login.tailscale.com/admin/settings/keys)** (Personal plan is free; you can sign in with GitHub or Google).
   2. Open **Settings → Keys** and click **Generate auth key...**.
   3. Give it a description (e.g. `upnomad-lab`), check **Reusable** (so both Master and Worker can use the same key), pick an expiration (e.g. 90 days), and click **Generate key**.
   4. Copy the generated `tskey-auth-...` string immediately (**Tailscale only displays it once**).
   5. Export it in your terminal before running `un`:
      ```bash
      # bash / zsh
      export TS_AUTHKEY="tskey-auth-xxxxxxxxxxxxxxxx"
      ```
      ```fish
      # fish shell
      set -gx TS_AUTHKEY "tskey-auth-xxxxxxxxxxxxxxxx"
      ```

---

## Step 1: Preview the Generated Master Config (`--dry-run`)

Inspect the Nomad Master HCL configuration before touching the VPS:

```bash
un master init <USER>@<MASTER_IP>:<MASTER_SSH_PORT> \
  --key ~/.ssh/upnomad_lab \
  --name master-01 \
  --datacenter nat-lab \
  --context-name nat-lab \
  --mesh tailscale \
  --dry-run
```

---

## Step 2: Bootstrap the 1 GB NAT Nomad Master

```bash
un master init <USER>@<MASTER_IP>:<MASTER_SSH_PORT> \
  --key ~/.ssh/upnomad_lab \
  --name master-01 \
  --datacenter nat-lab \
  --context-name nat-lab \
  --mesh tailscale
```

What `un master init` automates over SSH:
1. Installs `curl` / `unzip` if absent and creates a **1 GB `/swapfile`** if swap is not yet active.
2. Installs **Tailscale**, joins your tailnet, and discovers the Master's `100.x.x.x` mesh IP.
3. Generates an **ECDSA P-256 mTLS PKI** (`ca.pem`, `server.pem` with SANs for `127.0.0.1`, `server.global.nomad`, and the Tailscale IP) locally under `~/.config/un/clusters/nat-lab/pki/`.
4. Installs HashiCorp **Nomad (`2.0.7`)**, uploads TLS certs + `/etc/nomad.d/nomad.hcl` (`server.enabled = true`, `client.enabled = false`), and enables `nomad.service`.
5. Runs `nomad acl bootstrap`, saves your operator token (`0600`) locally, and activates the **`nat-lab`** context in `~/.config/un/contexts.yaml`.

Verify the Master is healthy over the automatic SSH tunnel:

```bash
un context
un status
```

---

## Step 3: Add the 1 GB NAT Nomad Worker

```bash
# Optional dry-run preview
un worker add <USER>@<WORKER_IP>:<WORKER_SSH_PORT> \
  --key ~/.ssh/upnomad_lab \
  --name worker-01 \
  --env staging \
  --region nat-lab \
  --mesh tailscale \
  --dry-run

# Actual provisioning
un worker add <USER>@<WORKER_IP>:<WORKER_SSH_PORT> \
  --key ~/.ssh/upnomad_lab \
  --name worker-01 \
  --env staging \
  --region nat-lab \
  --mesh tailscale
```

What `un worker add` automates:
1. Creates a 1 GB swapfile (if absent) and installs **Docker Engine**.
2. Installs **Tailscale** and retrieves the worker's `100.x.x.x` mesh IP.
3. Issues a unique worker client certificate signed by the Master's CA (`~/.config/un/clusters/nat-lab/pki/ca.pem`).
4. Installs Nomad, writes `/etc/nomad.d/nomad.hcl` (`client.enabled = true`, `host_network "mesh"` on `tailscale0`, `servers = ["<MASTER_TAILSCALE_IP>:4647"]`), and starts `nomad.service`.

---

## Step 4: Verify the Full 2-Node Cluster

```bash
un status
un machine ls
```

Expected output once the worker registers (~5–10 seconds):
- `Servers: 1`
- `Workers: 1/1 ready`
- `worker-01` listed as `ready` / `eligible` with `ENV=staging`, `REGION=nat-lab`, and its `100.x` mesh IP.

---

## Choosing `--mesh` for Other VPS Topologies

| Topology | `--mesh` Flag | Notes |
| :--- | :--- | :--- |
| **Master NAT + Worker NAT** *(this guide)* | `--mesh tailscale` | Required so Master and Worker can reach `:4647` across NAT. |
| **Master Dedicated IP + Worker NAT** | `none` *(single worker)* / `tailscale` *(multi-worker)* | Worker dials Master's public IP `:4647` over mTLS; Tailscale needed only if containers across multiple NAT workers talk directly. |
| **Master Dedicated IP + Worker Dedicated IP** | `none` or `tailscale` | Direct mTLS `:4647` works out of the box; Tailscale optional for private east-west traffic. |
