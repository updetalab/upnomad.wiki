# `upnomad` Wiki

Welcome to the **`upnomad` (`un`)** documentation wiki — a single Go binary to operate your HashiCorp Nomad stack with ease.

## Guides

1. **[SSH Pre-Config](SSH-Pre-Config)** — Prepare SSH keys, passwordless login (`ssh-copy-id`), and passwordless `sudo` on fresh VPS nodes (including custom NAT SSH ports).
2. **[NAT 1 GB Lab Walkthrough (`v0.0.1`)](NAT-1GB-Lab-Walkthrough)** — End-to-end guide to turn two 1 GB / 1 Core NAT VPSes into a Nomad Master + Worker cluster over Tailscale mesh and mTLS.

---

## Core Concepts in `upnomad`

- **Nomad Server (Master):** Stores cluster state, runs the scheduler, exposes HTTPS API (`:4646`) and RPC (`:4647`). Kept server-only (`client.enabled = false`) on 1 GB VPSes (~80–150 MB RAM).
- **Nomad Client (Worker):** Runs Docker containers and dials **outbound** to the Master on port `4647`. Because workers dial outbound, workers behind NAT can still join seamlessly.
- **Built-in mTLS PKI:** `un` generates a cluster CA (`ca.pem`) plus server and per-worker client certificates (`crypto/x509`) locally under `~/.config/un/clusters/<name>/pki/`.
- **Automatic SSH Tunnel:** Port `4646` stays off the public internet; `un` opens an ephemeral SSH tunnel on demand when you run `un status`, `un machine ls`, or `un ls`.
