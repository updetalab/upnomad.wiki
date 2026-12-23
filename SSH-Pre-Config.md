# SSH Pre-Configuration (Before Running `un`)

`upnomad` (`un`) connects over OpenSSH in **non-interactive mode** (`BatchMode=yes`) and requires passwordless **`sudo -n`** access on target VPSes.

You can let `un` handle key injection and sudo verification automatically with **`un vm register --copy-id`**, or set it up manually.

---

## Option A (Recommended): Automated Setup via `un vm register`

1. Ensure you have an SSH key on your laptop (for example `~/.ssh/id_ed25519` or `~/.ssh/upnomad_lab`):
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/upnomad_lab -C "upnomad-lab"
   ```
2. Register each VPS alias and let `un` copy your `.pub` key and verify/configure passwordless `sudo`:
   ```bash
   un vm register master-01 root@<MASTER_IP>:<MASTER_SSH_PORT> -i ~/.ssh/upnomad_lab --role master --copy-id
   un vm register worker-01 ubuntu@<WORKER_IP>:<WORKER_SSH_PORT> -i ~/.ssh/upnomad_lab --role worker --copy-id
   ```
   > **Note:** Even without `un vm register`, `un master init`, `un worker add`, and `un db init-node` automatically check SSH access first and prompt to inject `<key>.pub` if needed (or pass `--copy-id`).
   > Registered aliases are saved in **`~/.config/un/vms.yaml`**, so subsequent commands only need the alias (`un master init master-01`, `un worker add worker-01`, `un vm ssh worker-01`).

---

## Option B: Manual `ssh-copy-id` & `sudo` Setup

### 1. Copy Your Public Key (`ssh-copy-id`)

```bash
# Master VPS
ssh-copy-id -p <MASTER_SSH_PORT> -i ~/.ssh/upnomad_lab.pub root@<MASTER_IP>

# Worker VPS
ssh-copy-id -p <WORKER_SSH_PORT> -i ~/.ssh/upnomad_lab.pub root@<WORKER_IP>
```

### 2. (Optional) Create a Dedicated `ubuntu` Sudo User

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

> **Important:** `ssh-copy-id` uses the `.pub` file, while `ssh` / `un -i` uses the **private key** (without `.pub`). If you accidentally pass `.pub` to `un -i` and the matching private key exists alongside it, `un` automatically resolves the private key.

---

## Preflight Verification Checklist

Verify manually (or run `un vm ls` after `un vm register`):

```bash
ssh -o BatchMode=yes -p <SSH_PORT> -i ~/.ssh/upnomad_lab <USER>@<VPS_IP> \
  'sudo -n true && uname -a && free -h'
```

---

## Common Issues

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `Permission denied (publickey)` | Public key not yet copied or wrong `-i` key path | Run `un vm register ... --copy-id` or `ssh-copy-id -p <PORT> -i <PUBKEY> <USER>@<IP>`. |
| `sudo: a password is required` | User lacks `NOPASSWD:ALL` in sudoers | Re-run `un vm register` interactively or add `<USER> ALL=(ALL) NOPASSWD:ALL` in `/etc/sudoers.d/`. |
| SSH timeout / refused on port `22` (NAT VPS) | Provider forwards SSH on a custom port | Pass `<USER>@<IP>:<NAT_PORT>` or `-p <NAT_PORT>`. |
| `~/.ssh/config` host alias | Port omitted on purpose | Leaving `:PORT` / `-p` out lets OpenSSH read `Port`/`HostName`/`IdentityFile` from `~/.ssh/config`. |

---

Next: **[NAT 1 GB Lab Walkthrough (`v0.0.1`)](NAT-1GB-Lab-Walkthrough)**
