# Archive — sunset apps

Not synced by Argo CD (the root app only watches `apps/`). Kept for reference.

| App            | Sunset     | Notes                                                        |
| -------------- | ---------- | ------------------------------------------------------------ |
| Home Assistant | 2026-12-06 |                                                              |
| Immich         | 2026-12-06 | Photos stay on the NAS: `10.10.10.10:/volume1/Immich` (PV is `Retain`) |
| ImmichFrame    | 2026-12-06 | Ran in the `immich` namespace                                |

## Reviving one

1. `git mv archive/<app> apps/<app>` and `git mv archive/<app>.yaml apps/<app>.yaml`
   (the Application's `path:` already says `apps/<app>`).
2. Commit and push; Argo CD picks it up.
3. Record it in [docs/log.md](../docs/log.md).
