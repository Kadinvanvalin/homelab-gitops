# 04 — Minecraft (Java) + VPN access

> Pinned: Paper **26.3** on `itzg/minecraft-server:2026.11.1-java25` (26.x needs Java 25),
> backups `itzg/mc-backup:2026.12.1`. Bump deliberately and record it in [log.md](../log.md).

## What gets deployed

Argo CD Application `apps/minecraft.yaml` → manifests in `apps/minecraft/`:

| Piece        | Detail                                                                    |
| ------------ | ------------------------------------------------------------------------- |
| Image        | `itzg/minecraft-server:2026.11.1-java25` — pinned, never `latest`         |
| Server type  | `TYPE=PAPER`, `VERSION=26.3`                               |
| Memory       | `MEMORY=4G` heap, pod limit 5Gi (Optiplex has 8 GB; leaves ~3 GB for OS + k3s) |
| Settings     | `EULA=TRUE`, `ENABLE_WHITELIST=TRUE`, `ENFORCE_WHITELIST=TRUE`, `DIFFICULTY`, `MOTD`, `OPS` + `WHITELIST` (usernames, comma-separated) |
| RCON         | `ENABLE_RCON=TRUE`, password from Secret `minecraft-rcon` (from 1Password, not in git) |
| Storage      | PVCs `minecraft-data` + `minecraft-backups`, `local-path`, 20Gi each      |
| Service      | `LoadBalancer`, `metallb.universe.tf/loadBalancerIPs: 10.10.10.241`, TCP 25565. RCON (25575) **not** exposed |
| Backups      | `itzg/mc-backup` sidecar → tarball every 24h (first 10 min after start), prune after 7 days. Copy off-box later |
| Kind         | `StatefulSet`, 1 replica — two servers on one world corrupts it          |

Create the RCON secret **before pushing** (Argo won't create it since it's not in git; the pod
won't start without it):

```bash
kubectl create namespace minecraft
kubectl create secret generic minecraft-rcon -n minecraft \
  --from-literal=rcon-password="$(op read 'op://Homelab/minecraft - rcon/password')"
```

## UniFi: let VPN players in (and only to Minecraft)

1. **VPN server:** UniFi → Settings → VPN → **VPN Server** → WireGuard (or Teleport for
   the easiest invites). Note the client subnet in [architecture.md](../architecture.md#network).
2. **One client per friend.** Name it after them so you can revoke one person. Send them the
   config/QR code over Signal or 1Password share — not plain email.
3. **Firewall** (Settings → Security / Firewall rules, from the VPN network to the LAN):
   - Allow `VPN subnet → 10.10.10.241` TCP `25565`
   - Allow `VPN subnet → 10.10.10.1` UDP/TCP `53` (DNS), if their client uses the gateway for DNS
   - **Block** `VPN subnet → 10.10.10.0/24` everything else
4. Track who has access in the `unifi - vpn` 1Password note.

## What players do

1. Install the WireGuard app (or UniFi Teleport) and import the config I sent.
2. Connect the VPN.
3. Minecraft Java → Multiplayer → Add Server → `10.10.10.241`.
4. Tell me their exact Minecraft username so I can whitelist them.

## Verify

```bash
kubectl get pods,svc -n minecraft     # pod Running, svc EXTERNAL-IP 10.10.10.241
nc -vz 10.10.10.241 25565             # from the LAN: succeeded
```

- [ ] I can join from my own PC on the LAN
- [ ] A phone on cellular + VPN can reach `10.10.10.241:25565`
- [ ] The same phone on VPN **cannot** reach `10.10.10.228:22` (firewall works)
- [ ] A backup file shows up after the first scheduled run

Day-to-day ops (whitelist, restore, upgrade) → [operations/minecraft.md](../operations/minecraft.md)
