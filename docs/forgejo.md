# Forgejo on pi-cluster

Notes for the manifests in `apps/base/forgejo` and `apps/staging/forgejo`, and the related cluster changes made on 2026-12-02.

## Architecture

- **pi-cluster** (control plane `avraham-server`, worker `metuselah-worker`) runs the Forgejo server.
- **arch-cluster** (single node `archd3n`) runs the Forgejo Actions runner. The runner polls Forgejo over HTTP on port 3000, so the two clusters don't need to be joined.
- Git over SSH goes to port 2222.
- Based on Mischa van den Burg's Forgejo server gist, adapted for a basic k3s setup (see "Differences from the reference gist").

## Disabled apps

`apps/staging/kustomization.yaml` has `linkding`, `audiobookshelf` and `mealie` commented out, so pi-cluster serves only Forgejo. Their manifests are kept in `apps/base` and `apps/staging`.

Flux prunes resources that leave the kustomization. Disabling an app therefore deletes its pods, volumes and data. Uncommenting it later redeploys it with empty volumes.

## Manifest notes

### `apps/base/forgejo/deployment.yaml`

- **`strategy: Recreate`**: the volume is ReadWriteOnce, so two pods must never run at once.
- **`fix-permissions` init container**: local-path volumes are hostPath-backed. `fsGroup` is not applied to them, and the kubelet creates `subPath` directories owned by root. The init container creates `data/` and `config/` on the volume and gives them to uid 1000 before Forgejo starts.
- **One volume, two `subPath` mounts**: `data` is mounted at `/var/lib/gitea` (repos, SQLite, LFS) and `config` at `/etc/gitea` (`app.ini`).
- **`INSTALL_LOCK: "true"`**: there is no web install page, so nobody on the LAN can claim the instance first. Create the admin user from the CLI:

  ```
  kubectl -n forgejo exec deploy/forgejo -- forgejo admin user create --admin --username <user> --email <email> --random-password
  ```

- **`PER_WRITE_TIMEOUT` and `PER_WRITE_PER_KB_TIMEOUT` set to `-1`**: no per-write timeout, so large pushes over slow links don't fail.
- **`DISABLE_REGISTRATION: "true"`**: accounts are created by the admin only.
- **Probes**: readiness and liveness both use `/api/healthz`.
- **Container security context**: non-root uid 1000, no privilege escalation, all capabilities dropped, `RuntimeDefault` seccomp profile.

### `apps/base/forgejo/service.yaml`

- **`type: LoadBalancer`**: k3s ServiceLB listens on every node IP, so ports 3000 and 2222 are also reachable on `avraham-server`.

### `apps/staging/forgejo/node-patch.yaml`

- **`nodeSelector: storage: ssd`**: pins Forgejo to `metuselah-worker`, the same way the other apps were pinned.
- **Tolerations for `unreachable` and `not-ready` without `tolerationSeconds`**: Methuselah is powered off often. The pod stays bound to it instead of being evicted, and resumes when the node boots. The local-path volume lives on Methuselah anyway.
- **`DOMAIN`, `SSH_DOMAIN` and `ROOT_URL` set to `192.168.1.12`**: that is `avraham-server`, which is always on, and ServiceLB exposes the ports there too.
- **Resources: 100m CPU and 256Mi memory requested, 1Gi memory limit**: Methuselah has 4 GB of RAM.

## Grafana admin credentials

`grafana.adminPassword` was removed from `monitoring/controllers/base/kube-prometheus-stack/release.yaml`. Grafana now reads `admin.existingSecret: grafana-admin-secret`, with the keys `admin-user` and `admin-password`. The secret is SOPS-encrypted in `monitoring/configs/staging/kube-prometheus-stack/grafana-admin-secret.yaml`.

The old default password is still in git history, which is why it was changed. Grafana has no persistent volume (its `storage` volume is an `emptyDir`), so a password changed in the UI is lost on every pod restart. The secret is what makes the password stick.

## Differences from the reference gist

| Mischa's gist | Here | Why |
|---|---|---|
| CloudNativePG Postgres | SQLite | Simpler; Methuselah has 4 GB of RAM |
| 512Mi request, 2Gi limit | 256Mi request, 1Gi limit | Same |
| Longhorn (config) + Synology NFS (data) | One local-path volume | Basic k3s, no shared storage |
| Ingress, TLS, external-dns, separate SSH service | One ServiceLB service on the LAN IP | Lab only, no public DNS |
| ExternalSecret from Azure Key Vault | No secret needed | SQLite has no database credentials |
| CiliumNetworkPolicy | None | pi-cluster does not run Cilium |
| `USER_UID` / `USER_GID` env vars | Omitted | The rootless image does not use them |

## Deploy checklist

1. Power on Methuselah before pushing. The removed apps' volumes can only be cleaned up on that node, and while it's off they hang in Terminating.
2. Push. Flux applies the change.
3. Wait for `kubectl -n forgejo get pods` to show Ready, then create the admin user with the command above.
4. In Forgejo, create a runner (Site Administration > Actions > Runners; menu path not verified for v17). Copy the UUID into the arch-cluster runner ConfigMap. Put the token in a SOPS secret in arch-cluster, and never paste it into chat or logs.
