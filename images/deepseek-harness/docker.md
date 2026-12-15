# deepseek-harness

Unofficial multi-architecture Docker Hub image of [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) (`@deepseek-ai/dsh`).

Upstream `dsh web` intentionally binds only to `127.0.0.1` and enforces loopback `Host`/`Origin` checks. This image runs the official `dsh web` unmodified on `127.0.0.1:3079` and exposes `0.0.0.0:3080` via a lightweight built-in Node reverse proxy (HTTP + WebSocket) so reverse proxies and Cloudflare Tunnel can connect directly to the container name.

## Architectures And Tags

- `linux/amd64`: x86-64 Linux servers.
- `linux/arm64`: ARM64 Linux servers and Apple Silicon / ARM64 Docker hosts.
- `latest`: latest stable upstream GitHub Release successfully published here.
- Version tags such as `0.2.2`: corresponding upstream release, without the `v` prefix.

## Quick Start

```bash
docker run -d \
  --name deepseek-harness \
  --restart unless-stopped \
  -p 3080:3080 \
  -v deepseek-harness-data:/root/.dsh \
  -v "$(pwd)/workspace":/workspace \
  tozp/deepseek-harness:latest
```

## Docker Compose (with Cloudflare Tunnel)

> **Security Note:** This image keeps the upstream Web UI open without built-in login authentication. Protect the public hostname with Cloudflare Access (Zero Trust) when exposing it via Cloudflare Tunnel.

```yaml
services:
  deepseek-harness:
    image: tozp/deepseek-harness:latest
    container_name: deepseek-harness
    restart: unless-stopped
    volumes:
      - dsh_data:/root/.dsh
      - ./workspace:/workspace

  cloudflared:
    image: cloudflare/cloudflared:latest
    restart: unless-stopped
    command: tunnel --no-autoupdate run
    environment:
      TUNNEL_TOKEN: ${CLOUDFLARE_TUNNEL_TOKEN}
    depends_on:
      - deepseek-harness

volumes:
  dsh_data:
```

In your Cloudflare Zero Trust Tunnel Public Hostname settings, point the service URL directly to:

```text
http://deepseek-harness:3080
```
