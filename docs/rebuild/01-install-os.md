# 01 — Install Ubuntu Server

This is the **only** manual step. Keep the choices minimal. Ansible does everything else.

**Time:** ~30 min. **You need:** USB stick (≥4 GB), monitor + keyboard on the Optiplex, laptop with 1Password.

## Before you start

- [ ] Create the 1Password items `optiplex - kadin` (generate a password) and
      `optiplex - ssh key` (New Item → SSH Key → generate ed25519). See [secrets.md](../secrets.md).
- [ ] Download **Ubuntu Server 24.04 LTS** (or the newest LTS) from ubuntu.com/download/server.
- [ ] Write it to USB: open **balenaEtcher** (`brew install --cask balenaetcher`), select the ISO and the stick, Flash.

## BIOS (press F2 at the Dell logo)

- [ ] **Boot mode:** UEFI, Secure Boot can stay on (Ubuntu supports it).
- [ ] **SATA operation:** AHCI (not RAID), or the installer may not see the disk.
- [ ] **Power → AC Recovery:** *Power On*, so it comes back after a power cut.
- [ ] **Wake on LAN:** enable (optional, nice to have).
- [ ] If you set a BIOS password, save it as `optiplex - BIOS`.

Then F12 at the Dell logo → boot from the USB.

## Installer choices

| Screen              | Choose                                                                 |
| ------------------- | ---------------------------------------------------------------------- |
| Install type        | Ubuntu Server (**not** minimized)                                      |
| Network             | DHCP is fine — the fixed IP comes from UniFi (below)                   |
| Storage             | Use entire disk, **uncheck LVM** (simpler; one big `/`)                |
| Profile             | name `kadin`, server name `optiplex`, username `kadin`, password from `optiplex - kadin` |
| Ubuntu Pro          | Skip                                                                   |
| SSH                 | ✅ **Install OpenSSH server**. Import key: *No* (Ansible adds it)      |
| Featured snaps      | **None** (don't pick microk8s/docker here)                             |

Reboot, pull the USB.

## Pin the IP in UniFi

1. UniFi → **Client Devices** → find `optiplex` → **Settings → Fixed IP Address** → `10.10.10.228`.
2. Record the MAC address in [architecture.md](../architecture.md#hardware).
3. Reboot the Optiplex (or `sudo dhclient -r && sudo dhclient`) so it picks up the reservation.

## Put your SSH key on it (one time)

Ansible needs to log in once to take over. First set up the 1Password SSH agent and
`~/.ssh/optiplex.pub` ([secrets.md](../secrets.md#ssh-via-the-1password-agent)), then:

```bash
ssh-copy-id -f -i ~/.ssh/optiplex.pub optiplex
```

It asks for the `optiplex - kadin` password once. After this, logins use the 1Password agent.

(`-f` is needed because the private key lives in 1Password, not next to the `.pub` file.
Don't use `-i <(op read ...)`: ssh-copy-id adds `.pub` to the filename and fails with
`failed to open ID file '/dev/fd/11.pub'`.)

## Verify

```bash
ssh optiplex 'hostname && ip -4 addr show | grep 10.10.10.228'
```

- [ ] Prints `optiplex` and the IP, and did **not** ask for a password (Touch ID only).

Next → [02 — Ansible](02-ansible.md)
