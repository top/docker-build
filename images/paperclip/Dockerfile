# Slim control-plane image for paperclipai/paperclip.
# Strips bundled local agent CLIs/SDK binaries, embedded-postgres, musl binaries,
# dev/frontend build packages, and non-runtime docs/tests in the upstream stage BEFORE
# copying /app into the clean node:24-slim production stage so removed files are not
# retained in image layers.

ARG VERSION=latest
FROM ghcr.io/paperclipai/paperclip:${VERSION} AS upstream

RUN rm -rf \
      /app/packages/paperclip-runner/runner/target \
      /app/node_modules/.pnpm/@openai+codex* \
      /app/node_modules/.pnpm/@anthropic-ai+claude-agent-sdk* \
      /app/node_modules/.pnpm/opencode-* \
      /app/node_modules/.pnpm/@embedded-postgres* \
      /app/node_modules/.pnpm/@cursor+sdk-linux-* \
      /app/node_modules/.pnpm/@github+copilot-linux-* \
      /app/node_modules/.pnpm/*-musl@* \
      /app/node_modules/.pnpm/*linuxmusl* \
      /app/node_modules/.pnpm/storybook* \
      /app/node_modules/.pnpm/@turbo+* \
      /app/node_modules/.pnpm/@typescript+* \
      /app/node_modules/.pnpm/mermaid@* \
      /app/node_modules/.pnpm/three@* \
      /app/node_modules/.pnpm/@rolldown+* \
      /app/node_modules/.pnpm/lucide-react@* \
      /app/tests /app/doc /app/docs /app/screenshots /app/maps /app/evals /app/releases \
      /app/server/src /app/server/test-baselines /app/server/provider-assets

FROM node:24-slim AS production

RUN apt-get update && \
    apt-get install -y --no-install-recommends ca-certificates curl git openssh-client && \
    rm -rf /var/lib/apt/lists/* && \
    mkdir -p /paperclip

WORKDIR /app
COPY --from=upstream /app /app

ENV NODE_ENV=production
ENV HOST=0.0.0.0
ENV PORT=3100
ENV SERVE_UI=true
ENV PAPERCLIP_HOME=/paperclip

EXPOSE 3100

CMD ["node", "server/dist-runtime/index.mjs"]
