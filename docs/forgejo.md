# Forgejo on pi-cluster

Notes for the manifests in `apps/base/forgejo` and `apps/staging/forgejo`, and the related cluster changes made on 2026-12-02.

## Architecture

- **pi-cluster** (control plane `avraham-server`, worker `metuselah-worker`) runs the Forgejo server at `http://git.aldenvidal.com`.
- **arch-cluster** (single node `archd3n`) runs the Forgejo Actions runner. The runner polls `http://git.aldenvidal.com/`, so the two clusters don't need to be joined.
- Git goes over HTTP with a Forgejo access token. SSH (port 2222) is reachable only inside the cluster for now; see "Exposure".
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

- **`DISABLE_REGISTRATION: "true"`**: accounts are created by the admin only.
- **Probes**: readiness and liveness both use `/api/healthz`.
- **Container security context**: non-root uid 1000, no privilege escalation, all capabilities dropped, `RuntimeDefault` seccomp profile.

### `apps/base/forgejo/service.yaml`

- **ClusterIP**: pi-cluster has no ServiceLB, and apps are exposed through Traefik, the same convention as arch-cluster.

### `apps/staging/forgejo/ingress.yaml`

- **Traefik Ingress for `git.aldenvidal.com`** pointing to `forgejo:3000`. Traefik runs as a DaemonSet with host ports 80 and 443 on both nodes.

### `apps/staging/forgejo/node-patch.yaml`

- **`nodeSelector: storage: ssd`**: pins Forgejo to `metuselah-worker`, the same way the other apps were pinned.
- **Tolerations for `unreachable` and `not-ready` without `tolerationSeconds`**: Methuselah is powered off often. The pod stays bound to it instead of being evicted, and resumes when the node boots. The local-path volume lives on Methuselah anyway.
- **`DOMAIN`, `SSH_DOMAIN` and `ROOT_URL` set to `git.aldenvidal.com`**: the name the Traefik Ingress serves.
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
| Ingress, TLS, external-dns, separate SSH service | Traefik Ingress on the LAN, plain HTTP, no SSH exposure yet | Lab only; follows the repo's Traefik convention |
| ExternalSecret from Azure Key Vault | No secret needed | SQLite has no database credentials |
| CiliumNetworkPolicy | None | pi-cluster does not run Cilium |
| `USER_UID` / `USER_GID` env vars | Omitted | The rootless image does not use them |

## Exposure

- **DNS**: `git.aldenvidal.com` needs an A record pointing to `192.168.1.12`: in Cloudflare as DNS only (not proxied), or a local DNS or hosts entry. Without it, neither browsers nor the runner can reach Forgejo.
- **SSH (not set up)**: add an `ssh` entrypoint on host port 2222 to the Traefik HelmRelease in `infrastructure/controllers/base/traefik`, plus an `IngressRouteTCP` pointing to `forgejo:2222`.
- **Remote access (not set up)**: a cloudflared tunnel, like the other apps, with Cloudflare Access in front.

## Version notes

- Forgejo 17 rejects `PER_WRITE_TIMEOUT: "-1"` with `missing unit in duration`, a value the reference gist used on v13. The first start had already written `-1` into `app.ini` on the volume, so removing the env vars was not enough. They are now set explicitly to Forgejo's defaults (`30s` and `10s`), which overwrites the bad values in `app.ini` on every start.

## Deploy checklist

1. Power on Methuselah before pushing. The removed apps' volumes can only be cleaned up on that node, and while it's off they hang in Terminating.
2. Push. Flux applies the change.
3. Create the DNS record above.
4. Wait for `kubectl -n forgejo get pods` to show Ready, then create the admin user with the command above.
5. In Forgejo, create a runner (Site Administration > Actions > Runners; menu path not verified for v17). Copy the UUID into the arch-cluster runner ConfigMap. Put the token in a SOPS secret in arch-cluster, and never paste it into chat or logs.
