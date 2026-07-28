# Job Ops Flux CD Example

This example deploys Job Ops with Flux CD from the Kustomize manifest set at `deploy/kustomize`.

Use it as a starting point for your cluster config repository. In a production GitOps setup, this directory usually lives in the cluster repo, while this app repo publishes images and owns the chart.

## Resources

- `git-repository.yaml`: example Flux source for this app repo.
- `namespace.yaml`: creates the `job-ops` namespace.
- `kustomization.yaml`: reconciles the production Kustomize overlay.

## Secrets

The manifests expect a Kubernetes Secret named `job-ops-secrets`.

Create it with your existing Flux secret workflow, such as SOPS, External Secrets, Sealed Secrets, or a cloud secret manager. Do not commit plaintext credentials.

## Apply

If this lives in your Flux-managed cluster repo, commit it and let Flux reconcile.

For a one-off local check:

```bash
kubectl apply -f deploy/flux/job-ops/namespace.yaml
kubectl apply -f deploy/flux/job-ops/git-repository.yaml
kubectl apply -f deploy/flux/job-ops/kustomization.yaml
```
