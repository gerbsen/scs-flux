# scs-flux — Flux monorepo experiment

Kubernetes manifests for GitOps with Flux, structured after the
[monorepo guide](https://fluxcd.io/flux/guides/repository-structure/).

Currently a single `dev` environment (kind cluster). The pattern scales:
add `apps/<env>`, `infrastructure/<env>` and `clusters/<env>` directories
for each new environment.

## Layout

```console
├── apps
│   ├── base          # shared app definitions
│   └── dev           # dev overlay (patches on base)
├── infrastructure
│   ├── base          # cluster addons / controllers
│   └── dev
└── clusters
    └── dev           # Flux Kustomizations for the dev cluster
```

- The environment overlays sit on top of the shared `base` and set the
  target namespace (`scs-flux-dev`).
- `clusters/dev/` holds the Flux `Kustomization` resources that point at
  `infrastructure/dev` and `apps/dev`. `apps` has `dependsOn:
  infrastructure`, so addons/controllers reconcile first.
- `infrastructure/base` currently holds cert-manager (OCI Helm chart,
  pinned) and the `letsencrypt-prod` ClusterIssuer. `apps/base` still has
  a placeholder ConfigMap — replace it with the first real app.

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