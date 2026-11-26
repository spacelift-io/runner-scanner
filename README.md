# Scanner Runner Image

This repo contains the Dockerfile for the image Spacelift workers use to run discovery scans.

## Docker Repository

The image is pushed to the `public.ecr.aws/spacelift/runner-scanner` public repository, for
`linux/amd64` and `linux/arm64`.

## Branch Model

Pull requests build the image without pushing it.

All changes merged to `main` branch are automatically built and pushed to the Docker repository with the `future` tag.

Once it is considered stable, we can release it as `latest` by creating a tag (semver) and pushing it to the
repository. The image is pushed as both `latest` and the tag name. Example:

```bash
$ git tag -a v1.1.0 -m "Release v1.1.0"
$ git push origin v1.1.0
```

Every Monday at 08:20 UTC, a scheduled run rebuilds the newest `v*` tag to pick up base image security
patches. It pushes `latest` and a dated tag, e.g. `v1.1.0_20261130`. The same rebuild can be started by hand
with "Run workflow" on the "Build and push image" workflow in the Actions tab.
