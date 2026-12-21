# SSH Pre-Configuration (Before Running `un`)

`upnomad` (`un`) connects over OpenSSH in **non-interactive mode** (`BatchMode=yes`) and expects passwordless **`sudo -n`** access on the target VPS. Complete this one-time setup on each fresh VPS before running `un master init` or `un worker add`.

---

## 1. Create or Choose an SSH Key on Your Laptop

Check if you already have a public key:

```bash
ls -la ~/.ssh/*.pub
```

If you want a dedicated ED25519 key for your cluster/lab:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/upnomad_lab -C "upnomad-lab"
```

---

## 2. Copy Your Public Key (`ssh-copy-id`)

Fresh VPS providers usually give you initial `root` + password access.
If your VPS is behind **NAT**, use the custom SSH port assigned by your provider (for example `22145`). If it has a dedicated IP with standard SSH, use `-p 22`.

```bash
# Master VPS
ssh-copy-id -p <MASTER_SSH_PORT> -i ~/.ssh/upnomad_lab.pub root@<MASTER_IP>

# Worker VPS
ssh-copy-id -p <WORKER_SSH_PORT> -i ~/.ssh/upnomad_lab.pub root@<WORKER_IP>
```

> **Tip:** If your provider uses password authentication over a non-standard cloud user (e.g. `ubuntu`), replace `root@` with `ubuntu@`.

---

## 3. (Optional) Create a Dedicated `ubuntu` Sudo User

If your VPS only came with `root` and you prefer operating via a non-root sudo user:

```bash
ssh -p <SSH_PORT> -i ~/.ssh/upnomad_lab root@<VPS_IP> '
  id -u ubuntu >/dev/null 2>&1 || adduser ubuntu --gecos "" --disabled-password
  usermod -aG sudo ubuntu
  echo "ubuntu ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/ubuntu
  chmod 440 /etc/sudoers.d/ubuntu
  mkdir -p /home/ubuntu/.ssh
  cp /root/.ssh/authorized_keys /home/ubuntu/.ssh/
  chown -R ubuntu:ubuntu /home/ubuntu/.ssh
  chmod 700 /home/ubuntu/.ssh
  chmod 600 /home/ubuntu/.ssh/authorized_keys
'
```

> **Important:** Use `ssh-copy-id -i ~/.ssh/<key>.pub`, but use `-i ~/.ssh/<key>` **(without `.pub`)** for `ssh` commands.

Now test login as `ubuntu`:

```bash
ssh -o BatchMode=yes -p <SSH_PORT> -i ~/.ssh/upnomad_lab ubuntu@<VPS_IP> 'sudo -n true && echo "SSH + SUDO OK"'
```

---

## 4. Preflight Verification Checklist

Before running `un`, verify both VPSes pass a non-interactive check without prompting for any password:

```bash
# Master check
ssh -o BatchMode=yes -p <MASTER_SSH_PORT> -i ~/.ssh/upnomad_lab <USER>@<MASTER_IP> \
  'sudo -n true && uname -a && free -h'

# Worker check
ssh -o BatchMode=yes -p <WORKER_SSH_PORT> -i ~/.ssh/upnomad_lab <USER>@<WORKER_IP> \
  'sudo -n true && uname -a && free -h'
```

---

## 5. Common Issues

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `Permission denied (publickey)` | Public key not yet copied or wrong `-i` key path | Re-run `ssh-copy-id -p <PORT> -i <PUBKEY> <USER>@<IP>` and confirm file permissions (`chmod 600` on private key). |
| `sudo: a password is required` | User lacks `NOPASSWD:ALL` in sudoers | Run step 3 as `root` or add `<USER> ALL=(ALL) NOPASSWD:ALL` in `/etc/sudoers.d/`. |
| SSH timeout on port `22` (NAT VPS) | Provider forwards SSH on a custom port | Always pass `-p <NAT_PORT>` or `<USER>@<IP>:<NAT_PORT>`. |
| `fallocate failed: Text file busy` | Swap already mounted by provider | Safe to ignore; `un` automatically skips swap creation if `/proc/swaps` already has an active swapfile. |

---

Next: **[NAT 1 GB Lab Walkthrough (`v0.0.1`)](NAT-1GB-Lab-Walkthrough)**
