# scs-flux — Flux monorepo experiment

Kubernetes manifests for GitOps with Flux, structured after the
[monorepo guide](https://fluxcd.io/flux/guides/repository-structure/).

## Layout

```console
├── apps
│   ├── base          # shared app definitions
│   ├── production    # production overlay (patches on base)
│   └── staging       # staging overlay
├── infrastructure
│   ├── base          # cluster addons / controllers
│   ├── production
│   └── staging
└── clusters
    ├── production    # Flux Kustomizations per cluster
    └── staging
```

- Each environment has its own overlay on top of the shared `base`.
- `clusters/<env>/` holds the Flux `Kustomization` resources that point at
  `infrastructure/<env>` and `apps/<env>`. `apps` has `dependsOn:
  infrastructure`, so addons/controllers reconcile first.
- The `placeholder.yaml` ConfigMaps in each `base` exist only so the
  scaffold builds out of the box — replace them with real resources.

## Bootstrap

Flux needs this repo on a Git remote (or packaged as OCI artifacts).
Once a remote exists, bootstrap one environment, e.g.:

```console
flux bootstrap github \
  --owner=<org> --repository=scs-flux \
  --path=./clusters/staging --personal
```

Bootstrap writes the controllers and the `flux-system` GitRepository into
`clusters/staging/`. The `infrastructure.yaml` / `apps.yaml` Kustomizations
already reference `sourceRef: flux-system`, so they take effect once the
bootstrap kustomization includes them (or apply them with
`kubectl apply -f clusters/staging/`).

## Day-to-day

```console
flux reconcile source git flux-system        # pick up new commits
flux get kustomizations -A                   # reconciliation status
flux diff kustomization apps --namespace=flux-system
```