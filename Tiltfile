docker_build(
    "docker.io/menglincoding/job-ops",
    ".",
    dockerfile="Dockerfile",
    platform="linux/arm64",
)

k8s_yaml(kustomize("deploy/kustomize"))

k8s_resource(
    "job-ops",
    port_forwards=["3005:3001"],
)
