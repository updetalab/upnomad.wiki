# NAT 1 GB Lab Walkthrough (`v0.0.1`)

This guide walks through turning **two 1 GB RAM / 1 Core NAT VPSes** (worst-case hardware) into a working **Nomad Master + Nomad Worker** cluster using `upnomad`.

## Prerequisites

1. **Completed [SSH Pre-Config](SSH-Pre-Config)** on both VPSes (or use `un vm register ... --copy-id`).
2. **Go toolchain (`1.24+`)** on your laptop, or binary built from [github.com/updetalab/upnomad](https://github.com/updetalab/upnomad):
   ```bash
   go install github.com/updetalab/upnomad/cmd/un@latest
   ```
3. **One reusable Tailscale Auth Key** (needed when **both** Master and Worker are behind NAT without dedicated public IPs):
   1. Open **[Tailscale Admin Console](https://login.tailscale.com/admin/settings/keys)** → **Settings → Keys** → **Generate auth key...**.
   2. Check **Reusable** (and **Pre-authorized** if available so nodes join automatically).
   3. Export it before initializing the Master (by default `un master init` saves it `0600` in the context so `un worker add` reuses it automatically; pass `--no-save-tailscale-key` to opt out):
      ```bash
      export TS_AUTHKEY="tskey-auth-xxxxxxxxxxxxxxxx"
      ```

---

## Step 1: (Optional) Register VMs & Preview Master Config

```bash
un vm register master-01 ubuntu@<MASTER_IP>:<MASTER_SSH_PORT> -i ~/.ssh/upnomad_lab --role master --copy-id
un vm register worker-01 ubuntu@<WORKER_IP>:<WORKER_SSH_PORT> -i ~/.ssh/upnomad_lab --role worker --env staging --region nat-lab --copy-id
un vm ls

# Preview rendered Master HCL without touching the VPS
un master init master-01 --datacenter nat-lab --context-name nat-lab --dry-run
```

---

## Step 2: Bootstrap the 1 GB NAT Nomad Master

```bash
un master init master-01 --datacenter nat-lab --context-name nat-lab
# Or directly without registering first:
# un master init ubuntu@<MASTER_IP>:<MASTER_SSH_PORT> -i ~/.ssh/upnomad_lab --name master-01 --datacenter nat-lab --context-name nat-lab
```

What `un master init` automates over SSH (with live step progress & elapsed timer):
1. Installs `curl` / `unzip` if absent and creates a **1 GB `/swapfile`** if swap is not yet active.
2. Installs **Tailscale** (if not already active), joins your tailnet, and discovers the Master's `100.x.x.x` mesh IP.
3. Generates an **ECDSA P-256 mTLS PKI** (`ca.pem`, `server.pem`) locally under `~/.config/un/clusters/nat-lab/pki/`.
4. Installs HashiCorp **Nomad (`2.0.7`)**, uploads TLS certs + `/etc/nomad.d/nomad.hcl` (`server.enabled = true`, `client.enabled = false`), and starts `nomad.service`.
5. Bootstraps ACLs, saves your operator token (`0600`), saves & activates the **`nat-lab`** context in `~/.config/un/contexts.yaml`, and records `master-01` in `~/.config/un/vms.yaml`.

Verify the Master is healthy over the automatic SSH tunnel:

```bash
un context
un status
un master ls
```

---

## Step 3: Add the 1 GB NAT Nomad Worker

Because the active context (`nat-lab`) already stores your SSH key and reusable Tailscale auth key, you don't have to repeat `-i` or `TS_AUTHKEY`:

```bash
un worker add worker-01
# Or directly without registering first:
# un worker add ubuntu@<WORKER_IP>:<WORKER_SSH_PORT> --name worker-01 --env staging --region nat-lab
```

What `un worker add` automates:
1. Creates a 1 GB `/swapfile` if absent.
2. Installs core **Docker Engine** packages (`docker-ce`, `docker-ce-cli`, `containerd.io`) directly via APT.
3. Installs **Tailscale** (if not already active) and retrieves the worker's `100.x.x.x` mesh IP.
4. Signs a worker client certificate using the Master CA (`~/.config/un/clusters/nat-lab/pki/ca.pem`).
5. Installs Nomad, uploads `/etc/nomad.d/nomad.hcl` (`client.enabled = true`, `network_interface = "tailscale0"`, `host_network "mesh"`), and verifies `nomad.service` stays active.

---

## Step 4: Verify the 2-Node Cluster

Note: on a 1 Core / 1 GB VPS, Nomad client fingerprinting takes ~20–30 seconds after `nomad.service` starts before registering with the Master.

```bash
un master ls     # Master server members + leader status
un worker ls     # Worker (client) nodes
un machine ls    # Combined view: Masters + Workers
un status        # Combined summary
```

---

## Step 5: Teardown / Undo Cluster

To remove just one worker node (drain, uninstall Nomad on VPS, purge from Master):
```bash
un worker rm worker-01 -y
```

To tear down the entire cluster (uninstall Nomad on all workers + Master, clean local PKI/context, revert VPSes to non-Nomad):
```bash
un cluster destroy -y
```

---

## Choosing `--mesh` for Other VPS Topologies

| Topology | `--mesh` Flag | Notes |
| :--- | :--- | :--- |
| **Master NAT + Worker NAT** *(this guide)* | `--mesh tailscale` | Required so Master and Worker can reach `:4647` across NAT. |
| **Master Dedicated IP + Worker NAT** | `none` *(single worker)* / `tailscale` *(multi-worker)* | Worker dials Master's public IP `:4647` over mTLS; Tailscale needed only if containers across multiple NAT workers talk directly. |
| **Master Dedicated IP + Worker Dedicated IP** | `none` or `tailscale` | Direct mTLS `:4647` works out of the box; Tailscale optional for private east-west traffic. |
