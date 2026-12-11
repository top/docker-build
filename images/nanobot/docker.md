# nanobot

Unofficial multi-architecture Docker Hub image of [HKUDS/nanobot](https://github.com/HKUDS/nanobot).

Upstream does not publish pre-built container images; this image is built directly from upstream release tags for both `linux/amd64` and `linux/arm64`.

## Architectures And Tags

- `linux/amd64`: x86-64 Linux servers.
- `linux/arm64`: ARM64 Linux servers and Apple Silicon / ARM64 Docker hosts.
- `latest`: latest stable upstream GitHub Release successfully published here.
- Version tags such as `0.5.0`: corresponding upstream release, without the `v` prefix.

## Quick Start

Start the gateway and WebUI (port `8765` for WebUI, `18790` for gateway):

```bash
docker run -d \
  --name nanobot \
  --restart unless-stopped \
  -p 127.0.0.1:18790:18790 \
  -p 8765:8765 \
  -e NANOBOT_DOCKER_BOOTSTRAP=1 \
  -e NANOBOT_WEB_TOKEN=change-me \
  -v "${HOME}/.nanobot":/home/nanobot/.nanobot \
  tozp/nanobot:latest \
  gateway
```

Open `http://localhost:8765` and sign in with `NANOBOT_WEB_TOKEN` (if omitted, a random password is generated on first boot and printed in `docker logs nanobot`).

## Docker Compose

```yaml
services:
  nanobot-gateway:
    image: tozp/nanobot:latest
    restart: unless-stopped
    command: ["gateway"]
    ports:
      - "127.0.0.1:18790:18790"
      - "8765:8765"
    environment:
      NANOBOT_DOCKER_BOOTSTRAP: "1"
      NANOBOT_WEB_TOKEN: ${NANOBOT_WEB_TOKEN:-}
    volumes:
      - ~/.nanobot:/home/nanobot/.nanobot
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - SETGID
      - SETUID
    security_opt:
      - no-new-privileges:true
```

Start with `docker compose up -d`. For CLI commands, model provider setup, and chat channel configuration, refer to the [upstream repository](https://github.com/HKUDS/nanobot).
