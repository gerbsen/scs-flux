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
- The `placeholder.yaml` ConfigMaps in each `base` exist only so the
  scaffold builds out of the box — replace them with real resources.

## Bootstrap

Flux needs this repo on a Git remote (or packaged as OCI artifacts).
Once a remote exists, bootstrap the dev cluster:

```console
# generic git remote (works with Codeberg, self-hosted Git, …)
flux bootstrap git \
  --url=https://codeberg.org/<org>/scs-flux.git \
  --branch=main --path=./clusters/dev

# or a provider-specific variant, e.g.
flux bootstrap github --owner=<org> --repository=scs-flux --path=./clusters/dev --personal
flux bootstrap gitea  --host=<gitea-host> --repository=<org>/scs-flux --path=./clusters/dev
```

Bootstrap writes the controllers and the `flux-system` GitRepository into
`clusters/dev/`. The `infrastructure.yaml` / `apps.yaml` Kustomizations
already reference `sourceRef: flux-system`, so they take effect once the
bootstrap kustomization includes them (or apply them with
`kubectl apply -f clusters/dev/`).

## Day-to-day

```console
flux reconcile source git flux-system        # pick up new commits
flux get kustomizations -A                   # reconciliation status
flux diff kustomization apps --namespace=flux-system
```