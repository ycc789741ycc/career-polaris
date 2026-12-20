# The edge proxy (ADR 0053): TLS, one origin for the SPA and the api, and the
# per-address limits the app cannot see. Runs only on the droplet
# (deploy/droplet-1vcpu-2gb/); development and CI reach api and web directly.
#
# Caddy itself, plus one plugin, so it is built rather than pulled. Both are
# pinned: the Caddy version on the builder and the release it builds, and the
# rate-limit plugin by commit, since its last tag predates the Caddy it builds
# against.

FROM caddy:2.11.9-builder-alpine AS build
# Caddy 2.11.9 requires golang.org/x/net v0.60.0 and klauspost/compress
# v1.20.1, which carry CVE-2026-97044 and CVE-2026-97047 (HIGH, net/http
# denial of service; fixed in 0.64.0) and CVE-2026-116591 (HIGH, zstd; fixed in
# 1.20.2); the replaces build the fixed ones instead. Drop each once a Caddy
# release requires it or later, which `make scan` shows.
RUN xcaddy build v2.11.9 \
      --with github.com/mholt/caddy-ratelimit@5625512f24f6f59d6f64fb3aafe5eecff0b286db \
      --replace golang.org/x/net=golang.org/x/net@v0.64.0 \
      --replace github.com/klauspost/compress=github.com/klauspost/compress@v1.20.2 \
 # The builder gives the binary a file capability to bind ports below 1024.
 # Under no-new-privileges such a binary cannot even be executed, so it is
 # copied without one; the sysctl in compose opens the ports instead.
 && cat /usr/bin/caddy > /caddy && chmod 0755 /caddy

# The one stage: there is no dev or test variant of a proxy. Its Caddyfile is
# checked by `make lint`, with this image.
FROM caddy:2.11.9-alpine AS prod
COPY --from=build /caddy /usr/bin/caddy
COPY Caddyfile /etc/caddy/Caddyfile
COPY start.sh /usr/local/bin/start-proxy
# Not root. Ports 80 and 443 are opened by the unprivileged-port sysctl compose
# sets, not by a capability, which no-new-privileges would refuse anyway.
# libcrypto3 and libssl3 3.5.9-r0, as the base ships them, carry
# CVE-2026-107494 and CVE-2026-124709, and busybox, busybox-binsh and
# ssl_client 1.37.0-r31 CVE-2026-140044 (all HIGH). The fixes are pinned here
# until a caddy alpine tag ships them; then this line goes, and `make scan`
# shows it is safe to drop. busybox's later fixes are not in Alpine v3.24 yet
# and are excepted in .trivyignore.yaml. Alpine keeps only the newest build of
# a package, so an exact pin stops resolving when a newer one lands; each is a
# floor at its first fixed build instead.
RUN apk add --no-cache 'libcrypto3>=3.5.10-r0' 'libssl3>=3.5.10-r0' \
      'busybox>=1.37.0-r32' 'busybox-binsh>=1.37.0-r32' 'ssl_client>=1.37.0-r32' \
 && addgroup -S -g 10001 proxy \
 && adduser -S -D -H -u 10001 -G proxy proxy \
 && mkdir -p /data/caddy /config/caddy \
 && chown -R proxy:proxy /data /config \
 && chmod 0555 /usr/local/bin/start-proxy
USER proxy
CMD ["/usr/local/bin/start-proxy"]
