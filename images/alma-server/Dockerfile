# Wraps official ghcr.io/yetone/alma-server with:
#   1. Dynamic PUID / PGID support (for Synology NAS / host bind mounts)
#   2. 0.0.0.0:23001 listener via socat -> 127.0.0.1:23000 (upstream hardcodes loopback)

ARG VERSION=latest
FROM ghcr.io/yetone/alma-server:${VERSION}

USER root

RUN apt-get update && \
    apt-get install -y --no-install-recommends gosu socat && \
    rm -rf /var/lib/apt/lists/*

RUN cat <<'EOF' > /usr/local/bin/entrypoint.sh
#!/bin/bash
set -euo pipefail

PUID="${PUID:-1000}"
PGID="${PGID:-1000}"
LISTEN_PORT="${PORT:-23001}"
INTERNAL_PORT="${ALMA_INTERNAL_PORT:-23000}"

if [ "$(id -g alma)" != "$PGID" ]; then
  groupmod -o -g "$PGID" alma
fi
if [ "$(id -u alma)" != "$PUID" ]; then
  usermod -o -u "$PUID" alma
fi

mkdir -p /home/alma
chown -R "${PUID}:${PGID}" /home/alma

# Expose Web UI / API on 0.0.0.0:<LISTEN_PORT> -> upstream 127.0.0.1:<INTERNAL_PORT>
if [ "$#" -eq 0 ] || [ "$1" = "serve" ]; then
  export ALMA_PORT="$INTERNAL_PORT"
  socat "TCP-LISTEN:${LISTEN_PORT},bind=0.0.0.0,fork,reuseaddr" "TCP:127.0.0.1:${INTERNAL_PORT}" &
  SOCAT_PID=$!
  trap 'kill "$SOCAT_PID" 2>/dev/null || true' INT TERM EXIT
fi

exec gosu "${PUID}:${PGID}" alma-server "$@"
EOF
RUN chmod +x /usr/local/bin/entrypoint.sh

ENV HOME=/home/alma \
    PUID=1000 \
    PGID=1000 \
    PORT=23001 \
    ALMA_INTERNAL_PORT=23000

EXPOSE 23001 23019

HEALTHCHECK --interval=30s --timeout=5s --start-period=60s \
  CMD curl -fsS http://127.0.0.1:${PORT:-23001}/api/health >/dev/null || exit 1

ENTRYPOINT ["tini", "--", "/usr/local/bin/entrypoint.sh"]
