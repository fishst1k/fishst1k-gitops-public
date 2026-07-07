# fishst1k-gitops-public

Public GitOps test fixture for the Artisan edge (GitOps repo management feature).

This mirrors `fishst1k-gitops-private` but is a **public** repo, used to verify
the no-credential path: a customer repo with no PAT must sync **anonymously** —
the edge should create **no** repo secret (no ExternalSecret; Flux
`GitRepository` with no `secretRef`) and still reconcile.

- **`argocd/`** — plain manifests. ArgoCD repo, `aoap = argocd`. Deploys into
  the `fishst1k-public-demo` namespace.
- **`fluxcd/`** — Kustomize overlay. FluxCD repo, `aoap = fluxcd`. Deploys into
  `default` (per the edge's Flux target).

Resources use distinct names from the private fixture so both can run on the
same cluster at once. All workloads are non-root / PodSecurity-`restricted`-safe.

## Use in the test (§5 Case C)
Create two repos in the Edge UI with URL
`https://github.com/fishst1k/fishst1k-gitops-public.git`, owner `fishst1k`,
branch `main` — one ArgoCD (`aoap = argocd`), one FluxCD (`aoap = fluxcd`), and
**leave the credential empty**. Target your test cluster. Confirm they sync with
no `repo-*` secret created.
