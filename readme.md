# homelab

One Dell Optiplex running **k3s**, configured by **Ansible**, with apps deployed by
**Argo CD** from this repo. First workload: a **Java Minecraft server** that friends
reach over the **UniFi VPN**.

> **Rule for this repo:** if I did it by hand on the server, it goes in a doc or a playbook.
> Secrets live in 1Password; this repo only says *which* 1Password item to use.

## Start here

| I want to…                                  | Go to                                                     |
| ------------------------------------------- | --------------------------------------------------------- |
| Understand how it all fits together         | [docs/architecture.md](docs/architecture.md)              |
| Rebuild the server from a blank disk        | [docs/rebuild/](docs/rebuild/) — follow steps 01 → 04     |
| Find a password / key / token               | [docs/secrets.md](docs/secrets.md)                        |
| I can't SSH in (again)                      | [docs/operations/recovery.md](docs/operations/recovery.md) |
| Add a player, restore a backup, update MC   | [docs/operations/minecraft.md](docs/operations/minecraft.md) |
| See what changed and why                    | [docs/log.md](docs/log.md)                                |

## Rebuild from zero (the short version)

1. [Install Ubuntu Server](docs/rebuild/01-install-os.md) — the only manual step.
2. [Run Ansible](docs/rebuild/02-ansible.md) — users, SSH keys, hardening, k3s.
3. [Bootstrap the cluster](docs/rebuild/03-cluster.md) — MetalLB, Traefik, Argo CD.
4. [Deploy Minecraft](docs/rebuild/04-minecraft.md) — and let VPN players in.

Each step ends with a **Verify** section. Don't move on until it passes.

## Repo layout

Target layout (✅ = exists today, 🚧 = planned, not written yet):

```
readme.md                  ✅ this file
docs/                      ✅ all documentation
ansible/                   🚧 inventory + playbooks that configure the Optiplex
  inventory.yml
  site.yml
  roles/{base,k3s}/
bootstrap/                 ✅ applied once by hand: MetalLB pool, Traefik config, Argo CD root app
apps/                      ✅ everything Argo CD syncs (one folder per app)
  minecraft/               🚧
  home-assistant/          ✅ (from the old setup — see open questions)
  immich/, immichframe/    ✅ (from the old setup — see open questions)
adguard/, portainer/       ✅ docker-compose from the old setup, not part of the rebuild
```

## Open questions

Track these here until they're decided, then move the answer into the relevant doc and
[docs/log.md](docs/log.md).

- [ ] Do Home Assistant / Immich / ImmichFrame come back on the new install, or Minecraft only for now?
- [ ] Optiplex model, CPU, RAM, disk size (drives the Minecraft memory setting). Fill in [architecture.md](docs/architecture.md#hardware).
- [ ] Paper or vanilla Minecraft? (Docs assume **Paper** — faster, same Java client.)
- [ ] Argo CD points at `github.com/Kadinvanvalin/homelab-gitops`, but this repo is `homelab`. Which is the real one?
- [ ] Do AdGuard and Portainer run on this box or another one?
