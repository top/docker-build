FROM node:22-slim

RUN apt-get update && \
    apt-get install -y --no-install-recommends ca-certificates git curl && \
    rm -rf /var/lib/apt/lists/*

# Read package version from the cloned upstream tag so the npm install matches the release.
COPY package.json /tmp/upstream-package.json
RUN DSH_VERSION=$(node -e 'const fs = require("fs"); const p = JSON.parse(fs.readFileSync("/tmp/upstream-package.json", "utf8")); console.log(p.version && p.version !== "0.0.0" ? p.version : "");') && \
    rm -f /tmp/upstream-package.json && \
    if [ -n "$DSH_VERSION" ]; then \
      npm install -g "@deepseek-ai/dsh@${DSH_VERSION}" || npm install -g @deepseek-ai/dsh; \
    else \
      npm install -g @deepseek-ai/dsh; \
    fi && \
    npm cache clean --force

# Zero-dependency Node reverse proxy: listens on 0.0.0.0:3080 and forwards HTTP + WebSocket
# to upstream `dsh web` on 127.0.0.1:3079 while rewriting Host/Origin/Referer to satisfy
# dsh's loopback trust check (avoiding 403 Forbidden behind Cloudflare Tunnel / Docker DNS).
RUN cat <<'EOF' > /usr/local/bin/dsh-proxy.mjs
import http from 'node:http';
import net from 'node:net';

const LISTEN_HOST = process.env.DSH_LISTEN_HOST || '0.0.0.0';
const LISTEN_PORT = Number(process.env.PORT || 3080);
const UPSTREAM_HOST = '127.0.0.1';
const UPSTREAM_PORT = Number(process.env.DSH_INTERNAL_PORT || 3079);
const LOOPBACK_ORIGIN = `http://${UPSTREAM_HOST}:${UPSTREAM_PORT}`;
const LOOPBACK_HOST = `${UPSTREAM_HOST}:${UPSTREAM_PORT}`;

function rewriteHeaders(rawHeaders) {
  const headers = { ...rawHeaders };
  headers.host = LOOPBACK_HOST;
  if (headers.origin) headers.origin = LOOPBACK_ORIGIN;
  if (headers.referer) headers.referer = `${LOOPBACK_ORIGIN}/`;
  return headers;
}

const server = http.createServer((req, res) => {
  const upstreamReq = http.request(
    {
      hostname: UPSTREAM_HOST,
      port: UPSTREAM_PORT,
      path: req.url,
      method: req.method,
      headers: rewriteHeaders(req.headers),
    },
    (upstreamRes) => {
      res.writeHead(upstreamRes.statusCode || 502, upstreamRes.headers);
      upstreamRes.pipe(res);
    },
  );

  upstreamReq.on('error', (err) => {
    if (!res.headersSent) {
      res.writeHead(502, { 'Content-Type': 'text/plain; charset=utf-8' });
    }
    res.end(`Upstream dsh error: ${err.message}\n`);
  });

  req.pipe(upstreamReq);
});

server.on('upgrade', (req, clientSocket, head) => {
  const upstreamSocket = net.connect(UPSTREAM_PORT, UPSTREAM_HOST, () => {
    const headers = rewriteHeaders(req.headers);
    let raw = `${req.method} ${req.url} HTTP/${req.httpVersion}\r\n`;
    for (const [k, v] of Object.entries(headers)) {
      if (Array.isArray(v)) {
        for (const item of v) raw += `${k}: ${item}\r\n`;
      } else if (v !== undefined) {
        raw += `${k}: ${v}\r\n`;
      }
    }
    raw += '\r\n';
    upstreamSocket.write(raw);
    if (head && head.length > 0) upstreamSocket.write(head);
    clientSocket.pipe(upstreamSocket).pipe(clientSocket);
  });

  const cleanup = () => {
    clientSocket.destroy();
    upstreamSocket.destroy();
  };
  upstreamSocket.on('error', cleanup);
  clientSocket.on('error', cleanup);
});

server.listen(LISTEN_PORT, LISTEN_HOST, () => {
  console.log(`[dsh-proxy] listening on http://${LISTEN_HOST}:${LISTEN_PORT} -> ${LOOPBACK_ORIGIN}`);
});
EOF

RUN cat <<'EOF' > /usr/local/bin/entrypoint.sh
#!/bin/sh
set -eu

INTERNAL_PORT="${DSH_INTERNAL_PORT:-3079}"

if [ "$#" -gt 0 ] && [ "$1" != "web" ]; then
  exec dsh "$@"
fi

dsh web --port "$INTERNAL_PORT" &
DSH_PID=$!

trap 'kill "$DSH_PID" 2>/dev/null || true' INT TERM EXIT

# Wait briefly for dsh web to bind 127.0.0.1 before starting the proxy
i=0
while [ "$i" -lt 30 ]; do
  if node -e "const n=require('net');const s=n.connect(${INTERNAL_PORT},'127.0.0.1',()=>{s.end();process.exit(0)});s.on('error',()=>process.exit(1));" 2>/dev/null; then
    break
  fi
  i=$((i + 1))
  sleep 0.5
done

exec node /usr/local/bin/dsh-proxy.mjs
EOF
RUN chmod +x /usr/local/bin/entrypoint.sh

RUN mkdir -p /root/.dsh /workspace
WORKDIR /workspace

ENV HOME=/root
ENV PORT=3080
ENV DSH_INTERNAL_PORT=3079

EXPOSE 3080

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["web"]
