# freellmapi

Unofficial multi-architecture Docker Hub mirror/build of [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi).

FreeLLMAPI is an OpenAI-compatible proxy and smart router that aggregates free-tier API keys across multiple LLM providers behind a unified `/v1` endpoint with automatic failover and a local dashboard.

## Architectures And Tags

- `linux/amd64`: x86-64 Linux servers.
- `linux/arm64`: ARM64 Linux servers and Apple Silicon / ARM64 Docker hosts.
- `latest`: latest stable upstream GitHub Release successfully published here.
- Version tags such as `1.2.3`: corresponding upstream release, without the `v` prefix.

## Quick Start

Generate an encryption key first (used to encrypt stored provider API keys at rest):

```bash
ENCRYPTION_KEY="$(openssl rand -hex 32)"

docker run -d \
  --name freellmapi \
  --restart unless-stopped \
  -p 3001:3001 \
  -e ENCRYPTION_KEY="$ENCRYPTION_KEY" \
  -e PORT=3001 \
  -v freellmapi-data:/app/data \
  tozp/freellmapi:latest
```

Open the dashboard at `http://localhost:3001` or point OpenAI-compatible clients to `http://localhost:3001/v1`.

## Docker Compose

```yaml
services:
  freellmapi:
    image: tozp/freellmapi:latest
    container_name: freellmapi
    restart: unless-stopped
    ports:
      - "3001:3001"
    environment:
      PORT: "3001"
      ENCRYPTION_KEY: ${ENCRYPTION_KEY:?Set a 64-char hex ENCRYPTION_KEY}
    volumes:
      - freellmapi-data:/app/data

volumes:
  freellmapi-data:
```

Refer to the [upstream repository](https://github.com/tashfeenahmed/freellmapi) for provider configuration, routing strategies, and API usage.
