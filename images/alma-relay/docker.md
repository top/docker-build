# alma-relay

Unofficial multi-architecture Docker Hub mirror/build of [yetone/alma-relay](https://github.com/yetone/alma-relay).

Self-hosted end-to-end encrypted (E2E) relay server for connecting mobile Alma clients to your desktop or `alma-server` instance over the internet.

## Architectures And Tags

- `linux/amd64`: x86-64 Linux servers.
- `linux/arm64`: ARM64 Linux servers and Apple Silicon / ARM64 Docker hosts.
- `latest`: latest stable upstream release published here.
- Version tags such as `1.5.0`: corresponding upstream release, without the `v` prefix.

## Docker Compose (with Cloudflare Tunnel)

```yaml
services:
  alma-relay:
    image: tozp/alma-relay:latest
    container_name: alma-relay
    restart: unless-stopped
    ports:
      - "127.0.0.1:8787:8787"
    environment:
      HOST: "0.0.0.0"
      PORT: "8787"
```

When exposing via Cloudflare Tunnel on the same Docker network, point the Public Hostname service URL to:

```text
http://alma-relay:8787
```

Refer to the [upstream repository](https://github.com/yetone/alma-relay) for optional `RELAY_TOKEN_SECRET`, push notification keys (APNs/FCM), and TURN/coturn configuration.
