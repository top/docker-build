# paperclip

Unofficial slim control-plane multi-architecture Docker Hub image of [paperclipai/paperclip](https://github.com/paperclipai/paperclip).

Unlike the upstream ~7 GB all-in-one image, this build omits bundled local agent CLIs (`claude`, `codex`, `opencode`) and heavy build/dev toolchains, keeping only the Paperclip control-plane server, Web UI, and minimal utilities (`git`, `curl`, `openssh-client`) for orchestrating agents on external hosts or VMs.

## Architectures And Tags

- `linux/amd64`: x86-64 Linux servers.
- `linux/arm64`: ARM64 Linux servers and Apple Silicon / ARM64 Docker hosts.
- `latest`: latest stable upstream GitHub Release successfully published here.
- Version tags such as `0.1.0`: corresponding upstream release, without the `v` prefix.

## Docker Compose (External PostgreSQL + S3 + Cloudflare Tunnel)

> **Note:** Paperclip requires **PostgreSQL 15+**.

```yaml
services:
  paperclip:
    image: tozp/paperclip:latest
    container_name: paperclip
    restart: unless-stopped
    ports:
      - "127.0.0.1:3100:3100"
    environment:
      HOST: "0.0.0.0"
      PORT: "3100"
      SERVE_UI: "true"
      PAPERCLIP_HOME: "/paperclip"
      PAPERCLIP_DEPLOYMENT_MODE: "authenticated"
      PAPERCLIP_DEPLOYMENT_EXPOSURE: "private"
      PAPERCLIP_PUBLIC_URL: "https://paperclip.example.com"
      DATABASE_URL: "postgresql://paperclip:password@postgres-host:5432/paperclip"
      PAPERCLIP_MIGRATION_AUTO_APPLY: "true"
      PAPERCLIP_MIGRATION_PROMPT: "never"
      BETTER_AUTH_SECRET: "${BETTER_AUTH_SECRET}"
      PAPERCLIP_TOOL_ACTION_SIGNING_SECRET: "${PAPERCLIP_TOOL_ACTION_SIGNING_SECRET}"
      PAPERCLIP_SECRETS_MASTER_KEY: "${PAPERCLIP_SECRETS_MASTER_KEY}"
      # Optional S3-compatible object storage (MinIO / R2 / AWS S3)
      PAPERCLIP_STORAGE_MODE: "s3"
      PAPERCLIP_STORAGE_S3_BUCKET: "paperclip"
      PAPERCLIP_STORAGE_S3_REGION: "us-east-1"
      PAPERCLIP_STORAGE_S3_ENDPOINT: "https://s3.example.com"
      PAPERCLIP_STORAGE_S3_FORCE_PATH_STYLE: "true"
      AWS_ACCESS_KEY_ID: "${AWS_ACCESS_KEY_ID}"
      AWS_SECRET_ACCESS_KEY: "${AWS_SECRET_ACCESS_KEY}"
    volumes:
      - paperclip-data:/paperclip

volumes:
  paperclip-data:
```

When exposing via Cloudflare Tunnel on the same Docker network, point the Public Hostname service URL to:

```text
http://paperclip:3100
```

## First-Time Bootstrap & Onboarding Workarounds

In `authenticated` mode, generate the initial owner/CEO invite link from the running container:

```bash
docker exec -it paperclip npx paperclipai auth bootstrap-ceo
```

### Bypassing the Onboarding Step-4 Validation

The UI onboarding wizard restricts Step 4 to `Claude Code` and `Codex` and performs a live API handshake check. If you want to use your own model/gateway (e.g. `freellmapi`, `OpenCode`) or remote SSH execution:

1. Complete Steps 1–2 (creating your company prefix, e.g. `MYCO`) so the record is saved to PostgreSQL.
2. When blocked at Step 4, change the browser URL directly to:
   - `https://your-domain/MYCO/agents` (exits the wizard into the dashboard)
   - `https://your-domain/MYCO/agents/new?adapterType=opencode_local` (opens another adapter directly)
3. Alternatively, set `OPENAI_BASE_URL` (e.g. `http://freellmapi:3001/v1`) on the Paperclip container so the Codex validation handshake routes through your own OpenAI-compatible gateway.

### Connecting a Remote Linux VM via SSH

This slim image retains `openssh-client` and `git`. To execute harnesses on an external Linux VM over SSH, mount your SSH key and `known_hosts` into `/root/.ssh` (with `0600` key permissions), ensure the target CLI (e.g. `opencode`, `claude`, `codex`) is installed on the VM, and configure the SSH execution target in Paperclip.

Refer to the [upstream repository](https://github.com/paperclipai/paperclip) for org charts, agent adapters, and detailed configuration.
