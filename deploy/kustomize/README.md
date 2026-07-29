# Job Ops Kustomize Deployment

This is the source of truth for Kubernetes deployment.

## Layout

`deploy/kustomize` is a single production-ready manifest set. Flux reconciles this directory directly, and Skaffold can also apply it for local Kubernetes testing.

## Local

```bash
skaffold dev
```

Or compare the same Kustomize config with Tilt:

```bash
tilt up
```

The app is port-forwarded to:

```text
http://localhost:3005
```

In the homelab cluster, the Service is exposed as:

```text
http://<node-ip>:31000
```

## Production

The manifest set uses:

```text
docker.io/menglincoding/job-ops:latest
```

Flux reconciles `deploy/kustomize`.
