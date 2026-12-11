# syntax=docker/dockerfile:1

# BASE NODE BINARY SOURCE
FROM node:lts-alpine AS node-base

# MINIMAL RUNTIME BASE (shared by builder and release for cache reuse)
FROM alpine:latest AS runtime-base

RUN apk add --no-cache libstdc++ libgcc libatomic tini

COPY --from=node-base /usr/local/bin/node /usr/local/bin/node

# DEPENDENCIES (install once, split into lean build_modules + prod_modules)
FROM node-base AS deps

WORKDIR /app

COPY package.json package-lock.json ./

RUN --mount=type=cache,target=/root/.npm \
  npm ci --no-audit --no-fund --prefer-offline \
  && find node_modules -type f \( \
    -name '*.map' \
    -o -name '*.md' \
    -o -iname 'license' \
    -o -iname 'license.txt' \
    -o -iname 'changelog' \
    -o -iname 'changelog.txt' \
    -o -iname 'history' \
    -o -iname 'history.txt' \
    -o -name '.npmignore' \
    -o -name '.eslintrc*' \
    -o -name '.prettierrc*' \
  \) -delete \
  && find node_modules -type d \( \
    -name '__tests__' \
    -o -name 'docs' \
    -o -name '.github' \
  \) -prune -exec rm -rf {} + \
  && rm -rf node_modules/sqlite3/deps node_modules/sqlite3/src \
  && mkdir -p /out/tsc_extras \
  && cp -al node_modules/typescript /out/tsc_extras/typescript \
  && cp -al node_modules/@types /out/tsc_extras/@types \
  && npm prune --omit=dev --ignore-scripts --no-audit --no-fund \
  && cp -al node_modules /out/build_modules \
  && rm -rf /out/build_modules/typescript /out/build_modules/@types \
  && mv /out/tsc_extras/typescript /out/build_modules/typescript \
  && mv /out/tsc_extras/@types /out/build_modules/@types \
  && rm -rf /out/tsc_extras \
  && find node_modules -type f \( \
    -name '*.d.ts' \
    -o -name '*.d.mts' \
    -o -name '*.d.cts' \
  \) -delete \
  && mv node_modules /out/prod_modules

# BUILDER (uses lean runtime-base + build_modules; never pulls node:lts-alpine or eslint on src/ edits)
FROM runtime-base AS builder

WORKDIR /app

COPY --from=deps /out/build_modules ./node_modules
COPY package.json tsconfig.json ./
COPY src ./src

RUN node ./node_modules/typescript/bin/tsc --sourceMap false

# RELEASE (prod_modules is cached independently of src/; smoke-tests real release filesystem)
FROM runtime-base AS release

WORKDIR /app

ENV NODE_ENV=production
ENV NODE_OPTIONS="--max-old-space-size=640"

COPY --chmod=755 docker/docker-entrypoint.sh /docker-entrypoint.sh
COPY package.json ./
COPY --from=deps /out/prod_modules ./node_modules
COPY --from=builder /app/dist ./dist

RUN LOG_FILE_ENABLED=false node -e "require('sqlite3'); require('./dist/app.module'); require('./dist/module/discord/constant/discord-command.constant')" \
  && rm -rf /app/logs

VOLUME /app/logs
VOLUME /app/db

ENTRYPOINT [ "/sbin/tini", "--", "/bin/sh", "/docker-entrypoint.sh" ]
