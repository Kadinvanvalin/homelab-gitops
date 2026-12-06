# 02 — Configure the host with Ansible

**Time:** ~10 min. Run from the laptop, from the repo root.

## One-time laptop setup

```bash
brew install ansible 1password-cli kubectl helm
ansible-galaxy collection install -r ansible/requirements.yml
```

## What the playbook does

`ansible/site.yml` applies two roles to the hosts in `ansible/inventory.yml`.

**`base` role** — makes the box safe and boring:

- Installs the public key from 1Password for `kadin` (`authorized_keys`, exclusive).
- Hardens SSH: `PasswordAuthentication no`, `PermitRootLogin no`. **Keeps** the `kadin`
  password for sudo and console login, so being physically at the box always works.
- Firewall (`ufw`): allow 22 (SSH) and 6443 (kube API) from the LAN, plus what k3s and MetalLB need.
- `unattended-upgrades` for security patches; auto-reboot **off** (reboots are on my schedule).
- Timezone, NTP, basic packages (`curl`, `htop`, `vim`, `open-iscsi`, `nfs-common`).
- Disables swap (k3s prefers it off).

**`k3s` role** — installs Kubernetes:

- Installs a **pinned** k3s version (set in `inventory.yml`, not "latest") with
  `--disable servicelb` (MetalLB replaces it).
- Writes `/etc/rancher/k3s/config.yaml` instead of passing flags, so the config is a file in git.
- Copies the kubeconfig back to the laptop at `~/.kube/homelab.yaml` with the server address
  rewritten from `127.0.0.1` to `10.10.10.228`. No more manual `chmod` / `scp` / `sed`.

## Run it

```bash
ansible-playbook -i ansible/inventory.yml ansible/site.yml --ask-become-pass
```

The become password is `optiplex - kadin` in 1Password. (Later: pull it with an `op` lookup
so there's no prompt.)

It is safe to re-run any time; that's how config changes get applied.

## Verify

```bash
export KUBECONFIG=~/.kube/homelab.yaml
kubectl get nodes                               # optiplex   Ready
kubectl get pods -n kube-system | grep svclb    # prints nothing (servicelb is off)
ssh -o PubkeyAuthentication=no optiplex         # must be refused (passwords disabled)
```

- [ ] Node is `Ready`
- [ ] No `svclb` pods
- [ ] Password SSH is refused, key SSH works

Next → [03 — Cluster bootstrap](03-cluster.md)
