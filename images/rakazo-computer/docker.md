# Rakazo Computer Sandbox

Unofficial multi-architecture Docker Hub image of [elie222/rakazo](https://github.com/elie222/rakazo)'s local Docker sandbox computer (`computer` image).

Upstream publishes official images at `ghcr.io/elie222/rakazo/computer`.
This Docker Hub build is not published or supported by Rakazo.

## Architectures And Tags

- `linux/amd64`: x86-64 Linux servers.
- `linux/arm64`: ARM64 Linux servers and Apple Silicon / ARM64 Docker hosts.
- `latest`: latest stable upstream GitHub Release successfully published here.
- Version tags such as `0.16.0`: corresponding upstream release, without the `v` prefix.

## Usage

Used automatically by Rakazo's `supervisor` service (`RAKAZO_COMPUTER_IMAGE=tozp/rakazo-computer`) to spin up isolated sandbox computers.

For full setup and environment configuration, refer to the [upstream self-hosting guide](https://github.com/elie222/rakazo/blob/main/docs/self-host.md).
