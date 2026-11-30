# OpenMausBot (`omb`)

Unofficial multi-architecture Docker Hub image of [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) (`server` target).

This is the **pure `omb` server container** without bundled Caddy or pre-installed external CLI engines (`claude-code`, `codex`, `grok`, etc.).

Upstream publishes official images at `ghcr.io/milind-soni/openmausbot`.
This Docker Hub build is not published or supported by OpenMausBot.

## Architectures And Tags

- `linux/amd64`: x86-64 Linux servers.
- `linux/arm64`: ARM64 Linux servers and Apple Silicon / ARM64 Docker hosts.
- `latest`: latest stable upstream GitHub Release successfully published here.
- Version tags such as `0.1.186`: corresponding upstream release, without the `v` prefix.

## Quick Start

> Note: `init: true` (`--init`) and `--shm-size=512m` are recommended for the bundled Chromium browser and agent process hygiene.

```bash
docker run -d \
  --name openmausbot \
  --init \
  --shm-size=512m \
  --restart unless-stopped \
  -v openmausbot-data:/data \
  -e OMB_SERVER_NAME="mausbot-docker" \
  tozp/openmausbot:latest
```

## Pairing the iOS / Phone App

If connecting via **MausBot Relay** (`OMB_PHONE_RELAY=1`, no public port or domain needed):

```bash
docker run -d \
  --name openmausbot \
  --init \
  --shm-size=512m \
  --restart unless-stopped \
  -v openmausbot-data:/data \
  -e OMB_PHONE_RELAY="1" \
  -e OMB_SERVER_NAME="mausbot-docker" \
  tozp/openmausbot:latest

docker exec -it openmausbot openmausbot login --relay
docker exec -it openmausbot openmausbot pair --phone
```

If connecting via your own reverse proxy (Nginx / Caddy / Traefik / `cloudflared` Tunnel) in the same Docker bridge network, set `OMB_LAN=1` so `omb` listens on `0.0.0.0:8799` (accepting private/Docker-network connections) and set `OMB_PUBLIC_URL=https://your.domain.com`. Alternatively, mount a shared `edge` tmpfs volume at `/run/openmausbot` and proxy to `/run/openmausbot/http.sock`.

For full configuration and self-hosting documentation, refer to the [upstream repository](https://github.com/milind-soni/OpenMausBot).
