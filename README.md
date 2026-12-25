# Setup Buildx with Insecure Registry

A simple GitHub action calling the [setup-buildx action](https://github.com/docker/setup-buildx-action) and configuring an insecure registry.

> [!NOTE]  
> This action may be useful if you are using GitHub Actions in an isolated environment with an insecure registry. Do not use this action for public registries!

## Example

```yaml
- name: Checkout
  uses: actions/checkout@v7

- name: Setup Buildx with Insecure Registry
  uses: florian-sattler/setup-buildx-insecure-registry@v1
  with:
    url: 192.168.1.2:5000

- name: Build and push
  uses: docker/build-push-action@v7
  with:
    context: .
    push: true
    tags: 192.168.1.2:5000/my-image:latest
```

Use `@v1` to receive updates automatically, or a full version tag to pin a release.

## Arguments

### `url` (_required_)

The host and optional port of the insecure registry, without `http://` or `https://`. E.g. `192.168.1.2:5000` or `my-registry.local:3000`.

HTTPS is tried first without verifying the certificate, then HTTP.

### `buildkit-image`

The BuildKit image to use. Default: `moby/buildkit:buildx-stable-1`.

Override it if your runner cannot reach Docker Hub. The Docker daemon pulls this image, so it must be able to access the registry hosting it.

## Outputs

### `name`

The name of the created builder. It is also exported as `BUILDX_BUILDER`, so later `docker build` and `docker buildx build` steps use it automatically.

## Limitations

- Only builds are configured. `docker pull`, `docker push` and `docker login` use the Docker daemon, which needs its own [`insecure-registries`](https://docs.docker.com/reference/cli/dockerd/#insecure-registries) setting.
- Self-hosted runners must support Node 24 actions (runner version 2.327.1 or newer).
