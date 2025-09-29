## Setting up a local development environment

Setup instructions should work for both Docker (tested on a Mac with Docker Desktop)
and (rootless) Podman.

### Install prerequisites

- [gitlab-ci-local](https://github.com/firecow/gitlab-ci-local).
- Podman or Docker
- GNU Make
- `qemu-user-static` to enable cros-platform builds on Linux.

### Set up a container network for builds

To run CI jobs locally, a container network with DNS for container names enabled
is necessary. The default network has it disabled, so not suitable.
To create a new network named `localci` run

```shell
docker network create localci
```

### Set up a local container registry

Local container registry is needed for testing the `publish-oci` job.
To start a local registry container named `localci-registry` in background run

```
docker run -d --restart=on-failure -p 5001:5000 --name localci-registry --network localci \
    docker.io/library/registry:2
```

### Define local CI variables

Use the following example to create `.gitlab-ci-local-variables.yml`. Note
the `localci-registry` address matching the name of the local registry container
created earlier.

```shell
{
    read -rp 'DockerHub username: ' dockerhub_user
    read -rsp 'DockerHub token: ' dockerhub_token
    dockerhub_auth=$(printf '%s:%s' "$dockerhub_user" "$dockerhub_token" | base64)

    cat <<EOF >.gitlab-ci-local-variables.yml
---
CI_REGISTRY: 'localci-registry:5000'
CI_REGISTRY_IMAGE: 'localci-registry:5000/${CI_PROJECT_PATH}'
TRIVY_INSECURE: 'true'
COSIGN_ALLOW_HTTP_REGISTRY: 'true'
# cosign will not find Docker Hub credentials if the registry
# address in the auth file is not https://index.docker.io/v1/
# See https://github.com/sigstore/cosign/issues/587
HELM_REGISTRY_CONFIG:
  type: file
  values:
    '*': |
      {"auths": {
        "https://index.docker.io/v1/": {
          "auth": "${dockerhub_auth}"
        }
      }}
EOF
}
```

## Running builds locally

Run `make pipeline` to run the pipeline defined in [.gitlab-ci.yml](.gitlab-ci.yml).
Run `make publish-pipeline` to run the pipeline including the manual `publish` job.

See [Makefile](Makefile) for more details. Override `CONTAINER_NETWORK` if the
default `localci` is different from the network name created earlier.

## Releasing

- Remove the pre-release version identifier in [VERSION](VERSION).
- Create an annotated (to track the release date) Git tag using `vX.Y.Z` format.
  `X.Y.Z` must match the version in [VERSION](VERSION).
- Push the tag.
- Ensure the Git working tree is clean.
- Run `make tag-pipeline`.
- Increment the version number in [VERSION](VERSION) adding the `-0`
  identifier, and commit the change.
