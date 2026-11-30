# Rakazo App

Unofficial multi-architecture Docker Hub image of [elie222/rakazo](https://github.com/elie222/rakazo) (`app` image, shared by `api`, `worker`, `web`, `supervisor`, and `migrate`).

Upstream publishes official images at `ghcr.io/elie222/rakazo/app`.
This Docker Hub build is not published or supported by Rakazo.

## Architectures And Tags

- `linux/amd64`: x86-64 Linux servers.
- `linux/arm64`: ARM64 Linux servers and Apple Silicon / ARM64 Docker hosts.
- `latest`: latest stable upstream GitHub Release successfully published here.
- Version tags such as `0.16.0`: corresponding upstream release, without the `v` prefix.

## Usage

Use this image together with `tozp/rakazo-computer` and `postgres:16` in your Rakazo Docker Compose stack (setting `RAKAZO_IMAGE=tozp/rakazo-app` and `RAKAZO_COMPUTER_IMAGE=tozp/rakazo-computer`).

For full setup and environment configuration, refer to the [upstream self-hosting guide](https://github.com/elie222/rakazo/blob/main/docs/self-host.md).
