# cumora-server

Unofficial multi-architecture Docker Hub build of the API, WebSocket, and Web UI server for [yetone/cumora](https://github.com/yetone/cumora) using upstream's `server/docker/cumora-server.Dockerfile`.

Designed for pairing with your own **PostgreSQL**, **Redis**, and external **BYOA (Bring-Your-Own-Agent)** machines/VMs via `npx cumora`.

## Architectures And Tags

- `linux/amd64`: x86-64 Linux servers.
- `linux/arm64`: ARM64 Linux servers and Apple Silicon / ARM64 Docker hosts.
- `latest`: latest upstream release tag successfully published here.
- Version tags such as `0.18.11`: corresponding upstream tag, without the `v` prefix.

## Database Migration (First-Time / Upgrades)

Run the database migration job once before starting `cumora-server` (or after upgrading):

```bash
docker run --rm \
  -e DATABASE_URL="postgres://cumora:password@postgres-host:5432/cumora" \
  tozp/cumora-server:latest \
  npm run migrate
```

## Docker Compose (External PostgreSQL + Redis + Cloudflare Tunnel)

```yaml
services:
  cumora-server:
    image: tozp/cumora-server:latest
    container_name: cumora-server
    restart: unless-stopped
    ports:
      - "127.0.0.1:5181:5181"
    environment:
      NODE_ENV: "production"
      PORT: "5181"
      DATABASE_URL: "postgres://cumora:password@postgres-host:5432/cumora"
      REDIS_URL: "redis://redis-host:6379"
      OPENAI_API_KEY: "${OPENAI_API_KEY}"
      # Optional tier model overrides (brain vs cerebellum):
      # OPENAI_MODEL: "gpt-5.5"
      # OPENAI_MODEL_SUPPORT: "gpt-5.4-mini"
      # Optional default model pins for BYOA computers (e.g. pi on your Linux VM):
      # CUMORA_DEFAULT_PI_MODEL: ""
```

When exposing via Cloudflare Tunnel on the same Docker network, point the Public Hostname service URL to:

```text
http://cumora-server:5181
```

## Connecting Your Linux VM (BYOA)

On your Linux VM, run the Cumora BYOA daemon (`npx cumora`) to pair local harnesses (e.g. `pi`, `claude`, `codex`, `opencode`) with your `cumora-server` instance. Refer to the [upstream repository](https://github.com/yetone/cumora) for full `.env` options and BYOA pairing instructions.
