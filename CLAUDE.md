# k8s-home-ops

GitOps repo for `darkstar`, a single-node Talos cluster managed by Flux. Merging to `main` deploys.
This repo is public: never commit secrets, private URLs or internal addresses that aren't already here.

## Tools

- Tools are pinned in `.mise.toml` and only resolve inside this repo. From elsewhere, `kubectl`, `flux`
  and friends fail with "No version is set for shim".
- `.mise.toml` also sets `KUBECONFIG` and `TALOSCONFIG`. If mise isn't activated in the shell, use
  `mise exec -- kubectl ...`.
- `task -l` lists the available tasks (bootstrap, flux, k8s, talos, volsync, ansible).

## Layout

- `kubernetes/darkstar/apps/<namespace>/<app>/`: `ks.yaml` (Flux Kustomization) plus `app/` (manifests)
- `kubernetes/darkstar/components/`: shared Kustomize components (`volsync`, `gpu`, `alerts`)
- `kubernetes/darkstar/flux/`: cluster entry point and repositories
- `infrastructure/`: Talos and Ansible config
- `docker/`: compose stacks for hosts outside the cluster
- `.archive/` directories hold retired apps. Don't treat them as current examples.

## Conventions

- Change the cluster through Git, not `kubectl apply` or `edit`. Read-only commands and
  `--dry-run=server` are fine.
- List a new app's `ks.yaml` in its namespace's `kustomization.yaml`, and new manifests in the app's own.
- Secrets come from Infisical through an `ExternalSecret` using the `infisical` ClusterSecretStore.
- Renovate handles image and chart updates. Keep versions pinned.

### Storage

- The default storage class is `topolvm-thin-provisioner`. Name it explicitly.
- Data worth backing up: add the `components/volsync` component in `ks.yaml`, set `VOLSYNC_CLAIM` and
  `VOLSYNC_CAPACITY`, and use `existingClaim: "${VOLSYNC_CLAIM}"`.
- Caches and other disposable data: a standalone `app/pvc.yaml` with `existingClaim`, as in `tautulli`.
- Avoid letting a chart create a PVC in a release with `cleanupOnFail: true`: a failed upgrade can delete it.
- A Deployment with a `ReadWriteOnce` volume should use the `Recreate` strategy.

## Investigating problems

- Use `kubectl` and `flux` for current state. For anything about the past (restarts, outages, trends,
  "what happened"), also use the `grafana` MCP tools. Recreated pods reset their restart counts and lose
  their logs, so `kubectl` alone misses them.
- Metrics: `query_prometheus`, datasource `prometheus`.
- Logs: `query_loki_logs`, datasource `victorialogs`. It takes LogsQL, not LogQL, for example
  `k_namespace_name:"observability" k_pod_name:~"^grafana" error`.
- The Grafana MCP is read-only. Change dashboards and alerts through Git.

## Checks

- CI runs `flate test all` on pull requests. Run it locally before proposing a change under `kubernetes/`:
  `FLATE_PATH=./kubernetes/darkstar/flux/cluster flate test all`
