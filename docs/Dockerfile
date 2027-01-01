# overridden with the repo's .git by a named build context, empty for a plain build
FROM scratch AS git

FROM node:26.15.1@sha256:92161bd46fb90ae229ff170d73c37f231bb152f52d2264b72b8ac5d00c760f21 AS build

# mirrors the repo layout so git finds each page's history under docs/
WORKDIR /usr/src/app/docs
# renovate: datasource=npm depName=corepack
ARG COREPACK_VERSION=0.37.0
RUN npm install --global corepack@${COREPACK_VERSION} && corepack enable
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

COPY src/ src/
# for the last updated footer, mounted so .git stays out of the layers
RUN --mount=type=bind,from=git,target=/usr/src/app/.git pnpm build

# PROD IMAGE
FROM caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0
# caddy only writes to its config and data dirs
RUN addgroup -S app && adduser -S -G app app && chown app:app /config /data
USER app:app

COPY LICENSE LICENSE
COPY ./Caddyfile /etc/caddy/Caddyfile
COPY --from=build /usr/src/app/docs/src/.vitepress/dist /usr/share/caddy/docs

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=5s --retries=3 --start-period=15s --start-interval=1s CMD wget -nv -t1 --spider 'http://localhost:5000/docs/' || exit 1
