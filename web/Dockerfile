# syntax=docker/dockerfile:1.7@sha256:a57df69d0ea827fb7266491f2813635de6f17269be881f696fbfdf2d83dda33e
FROM node:22-alpine@sha256:0e1754758c2df4cfa3e68d59e2e1b7374bb7fd9ea6328eaaacf15cc934af8202 AS deps
WORKDIR /app
COPY package.json package-lock.json ./
# Extend Node's public roots for this dependency download.
RUN --mount=type=bind,source=certs/andrea-ca.crt,target=/tmp/andrea-ca.crt \
    npm cache clean --force \
    && NODE_EXTRA_CA_CERTS=/tmp/andrea-ca.crt npm ci --no-audit --no-fund
# picomatch is overridden for CVE-2026-33671; fail the build if the resolved
# version ever drops below the fixed release.
RUN node -e "const [a,b,c]=require('./node_modules/picomatch/package.json').version.split('.').map(Number); const ok=a>4||(a===4&&(b>0||c>=4)); if(!ok){console.error('picomatch too old');process.exit(1)} console.log('picomatch OK')"

FROM node:22-alpine@sha256:0e1754758c2df4cfa3e68d59e2e1b7374bb7fd9ea6328eaaacf15cc934af8202 AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

FROM node:22-alpine@sha256:0e1754758c2df4cfa3e68d59e2e1b7374bb7fd9ea6328eaaacf15cc934af8202 AS runner
WORKDIR /app
# API_BASE_URL is read at request time by src/app/api/[...path]/route.ts, so
# the Deployment value takes effect without rebuilding the image.
ENV NODE_ENV=production \
    NEXT_TELEMETRY_DISABLED=1 \
    PORT=3000 \
    HOSTNAME=0.0.0.0 \
    API_BASE_URL=http://api:8000

# The base image's `node` user is UID/GID 1000, matching the pods'
# securityContext (runAsUser/runAsGroup 1000).
COPY --from=builder --chown=node:node /app/.next/standalone ./
COPY --from=builder --chown=node:node /app/.next/static ./.next/static
COPY --from=builder --chown=node:node /app/public ./public

# Refresh only the Alpine runtime packages flagged by the deployed-image scan.
# Install fixed versions while retaining the pinned Node base and Alpine branch.
RUN --mount=type=bind,source=certs/andrea-ca.crt,target=/tmp/andrea-ca.crt \
    cat /etc/ssl/certs/ca-certificates.crt /tmp/andrea-ca.crt > /tmp/apk-ca.pem \
    && SSL_CERT_FILE=/tmp/apk-ca.pem apk add --no-cache --upgrade \
        'busybox>=1.37.0-r32' 'busybox-binsh>=1.37.0-r32' 'ssl_client>=1.37.0-r32' \
        'libcrypto3>=3.5.10-r0' 'libssl3>=3.5.10-r0' \
    && rm -f /tmp/apk-ca.pem

# The runner only executes `node server.js`. The base image's npm, corepack
# and yarn (and their bundled dependencies) are never run here but are scanned
# by trivy, so drop them: the deploy gate then reports only what actually ships.
# The deps/builder stages above keep npm.
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
        /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack \
        /opt/yarn* /usr/local/bin/yarn /usr/local/bin/yarnpkg

USER 1000:1000

EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
    CMD wget -qO- http://localhost:3000 >/dev/null 2>&1 || exit 1

CMD ["node", "server.js"]
