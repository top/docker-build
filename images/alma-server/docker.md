# alma-server

Unofficial multi-architecture Docker Hub build of [yetone/alma](https://github.com/yetone/alma) (`ghcr.io/yetone/alma-server`), tracking releases from [yetone/alma-releases](https://github.com/yetone/alma-releases).

Enhancements over the upstream image:
- **Binds `0.0.0.0:23001`** (upstream hardcodes `127.0.0.1`), so bridge-network port mapping and Cloudflare Tunnel work directly by container name (`http://alma-server:23001`).
- **Supports `PUID` / `PGID`** (defaults to `1000:1000`) for clean Synology NAS / host bind-mount permissions.
- Includes Go/Node hybrid backend, SQLite storage, and built-in Web UI (`23001` Web UI/API, `23019` direct mobile connection). No external PostgreSQL or Redis is required.

## Architectures And Tags

- `linux/amd64`: x86-64 Linux servers.
- `linux/arm64`: ARM64 Linux servers and Apple Silicon / ARM64 Docker hosts.
- `latest`: latest stable upstream release published here.
- Version tags such as `0.4.3030`: corresponding upstream release, without the `v` prefix.

## Docker Compose (Synology Container Manager + Optional Relay)

Find your Synology UID/GID via SSH (`id <your_user>`, commonly `1026` and `100`), create `/volume1/docker/alma/data`, and deploy as a Project in Synology Container Manager:

```yaml
services:
  alma-server:
    image: tozp/alma-server:latest
    container_name: alma-server
    restart: unless-stopped
    ports:
      - "23001:23001" # Web UI & API
      - "23019:23019" # Mobile direct connection
    environment:
      PUID: "1026"
      PGID: "100"
      TZ: "Asia/Shanghai"
      ALMA_TOOL_APPROVAL: "auto" # or "ask" to approve tools from Web UI / phone
      # Required when accessing via reverse proxy / Cloudflare Tunnel domain:
      # ALMA_ALLOWED_ORIGINS: "https://alma.ie9.org"
    volumes:
      - /volume1/docker/alma/data:/home/alma

  # Optional: self-hosted E2E encrypted relay for remote mobile access outside LAN
  alma-relay:
    image: tozp/alma-relay:latest
    container_name: alma-relay
    restart: unless-stopped
    ports:
      - "8787:8787"
    environment:
      HOST: "0.0.0.0"
      PORT: "8787"
```

When exposing via Cloudflare Tunnel on the same Docker network:
- Web UI (`alma-server`): `http://alma-server:23001`
- Mobile Relay (`alma-relay`): `http://alma-relay:8787`

Refer to the [upstream repository](https://github.com/yetone/alma) for remote access, relay pairing, and agent configuration.
