# scs-flux — Flux monorepo experiment

Kubernetes manifests for GitOps with Flux, structured after the
[monorepo guide](https://fluxcd.io/flux/guides/repository-structure/).

Currently a single `dev` environment. The pattern scales: add
`apps/<env>`, `infrastructure/<env>` and `clusters/<env>` directories for
each new environment.

## Layout

```console
├── apps
│   └── dev           # dev cluster app configs (compliance-monitor, ...)
├── infrastructure
│   ├── base          # cluster addons / controllers
│   └── dev
└── clusters
    └── dev           # Flux Kustomizations for the dev cluster
```

- Apps live directly in the environment overlay (`apps/dev`, namespace
  `scs-flux-dev`): with a single dev cluster there is no shared `apps/base`
  yet. Split base + patches out when a second environment or shared apps
  appear.
- `clusters/dev/` holds the Flux `Kustomization` resources that point at
  `infrastructure/dev` and `apps/dev`. `apps` has `dependsOn:
  infrastructure`, so addons/controllers reconcile first.
- `infrastructure/base` currently holds cert-manager (OCI Helm chart,
  pinned) and the `letsencrypt-prod` ClusterIssuer.

## Secrets (out-of-band)

This repository is **public**: plaintext secrets are never committed. Git
holds only *references* (names); the values live in the cluster.

| Secret | Namespace | Purpose |
| --- | --- | --- |
| `compliance-monitor-db` | `scs-flux-dev` | PostgreSQL password under key `db-password`, referenced by the HelmRelease via `postgres.existingSecret` |

Everything else (`compliance-monitor-tls`, the `letsencrypt-prod` ACME
account key, the webhook CA) is generated and renewed at runtime by
cert-manager — no action needed.

### Create `compliance-monitor-db` (e.g. after a cluster rebuild)

Generate a strong random password and pipe it straight into the Secret
without printing it (32 alphanumerics ≈ 190 bits of entropy):

```console
umask 077
tr -dc 'A-Za-z0-9' < /dev/urandom | head -c 32 > /tmp/pgpw
kubectl create secret generic compliance-monitor-db -n scs-flux-dev \
  --from-file=db-password=/tmp/pgpw
shred -u /tmp/pgpw    # or: rm -f /tmp/pgpw
```

### View it

```console
kubectl get secret compliance-monitor-db -n scs-flux-dev \
  -o jsonpath='{.data.db-password}' | base64 -d; echo
```

Copy the result into your password manager, then clear your scrollback.

### Notes

- Flux only prunes resources it manages, so the Secret survives HelmRelease
  uninstall/remediation — but nothing in git restores it either. Keep a
  copy in your password manager.
- Rotation: PostgreSQL reads the password **only at first initdb**. To
  rotate later, run `ALTER USER postgres PASSWORD '...'` inside the
  database (or delete the PVC to re-initialize) *and* update the Secret.
- If reproducibility across clusters ever matters, graduate to SOPS+age or
  an External Secrets Operator; out-of-band is fine for a dev cluster.

## Bootstrap (flux operator)

This cluster uses the new [flux operator](https://fluxcd.control-plane.io/operator/)
(CLI plugin: `flux plugin install operator`). The cluster entry point is
`clusters/dev/flux-instance.yaml` — a `FluxInstance` describing which Flux
distribution and components to install.

Because the operator must exist before anything can be reconciled, the
FluxInstance is applied once by the CLI, not by Flux itself:

```console
# 1. push this repo to a Git remote (Codeberg, GitHub, …)

# 2. install the operator + the Flux instance from the repo file
flux operator install -f clusters/dev/flux-instance.yaml

# 3. wire up Git sync: uncomment the `sync:` section in
#    clusters/dev/flux-instance.yaml (url/ref/path/pullSecret), or pass
#    --instance-sync-url / --instance-sync-ref / --instance-sync-path /
#    --instance-sync-creds to the install command
```

With `sync.path: ./clusters/dev` the operator creates the `flux-system`
GitRepository and root Kustomization (both named after the FluxInstance
namespace). They reconcile this directory — `infrastructure.yaml`,
`apps.yaml` and `flux-instance.yaml` itself — so the whole cluster state,
including Flux upgrades (bump `distribution.version`), is GitOps-managed.

## Day-to-day

```console
flux reconcile source git flux-system        # pick up new commits
flux get kustomizations -A                   # reconciliation status
flux diff kustomization apps --namespace=flux-system
```