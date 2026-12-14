# loukaniko85/caddy

Custom Caddy image: official Caddy + Cloudflare DNS-01 + CrowdSec bouncer/AppSec +
Cloudflare trusted-proxy ranges. Built by GitHub Actions → GHCR. The homelab host
only pulls.

## Modules

- `github.com/caddy-dns/cloudflare` — ACME DNS-01 (wildcard certs behind a tunnel)
- `github.com/hslatman/caddy-crowdsec-bouncer/http` — inline IP bouncer (L7)
- `github.com/hslatman/caddy-crowdsec-bouncer/appsec` — AppSec/WAF handler
- `github.com/WeidiDeng/caddy-cloudflare-ip` — auto-updated Cloudflare ranges for `trusted_proxies`

## Image

```
ghcr.io/loukaniko85/caddy:latest
```

Weekly scheduled rebuild picks up upstream updates. Pin a version tag
(e.g. `:2.11.9`) in production compose if you want stability over freshness.

## Verify

```
docker run --rm --entrypoint caddy ghcr.io/loukaniko85/caddy:latest list-modules | grep -E 'dns\.|crowdsec|appsec|cloudflare'
```
