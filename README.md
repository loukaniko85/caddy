# loukaniko85/caddy

Custom Caddy image built for a Cloudflare Tunnel + Authelia + CrowdSec homelab
stack. Built by GitHub Actions → GHCR; the host only pulls. One image with
everything the stack needs — nothing to compile on the (low-RAM) host.

Base: official Caddy **2.11.9** (`ARG CADDY_VERSION` in the Dockerfile).

## Modules (xcaddy)

| Module | Provides | Why it's here |
|---|---|---|
| `github.com/caddy-dns/cloudflare` | `dns.providers.cloudflare` | ACME **DNS-01** challenges via the Cloudflare API. Required for wildcard certs (`*.jjnas.me`); works with no inbound 80/443 (tunnel-only origin). Single API token needs Zone:Read + DNS:Edit. |
| `github.com/hslatman/caddy-crowdsec-bouncer/http` | `http.handlers.crowdsec`, `admin.api.crowdsec`, `crowdsec` app | Inline (L7) CrowdSec bouncer: enforces ban/captcha decisions on the **real client IP** (via Caddy's trusted-proxies resolution). Stream mode pulls decisions from the Local API. |
| `github.com/hslatman/caddy-crowdsec-bouncer/appsec` | `http.handlers.appsec` | Forwards requests to CrowdSec's AppSec component (`:7422`) for WAF inspection (virtual-patching + generic rules). |
| `github.com/WeidiDeng/caddy-cloudflare-ip` | `http.ip_sources.cloudflare` | Keeps `trusted_proxies` in sync with Cloudflare's published IP ranges — correct `client_ip` behind the tunnel/edge, no hand-maintained CIDR lists. |
| `github.com/mholt/caddy-ratelimit` | rate-limit handler | Per-client-IP request throttling in Caddy (e.g. slow down `/login` floods ahead of Authelia). |
| `github.com/caddyserver/transform-encoder` | `caddy.logging.encoders.transform` | Log transformation (e.g. before shipping to CrowdSec/Loki). |

Not included (deliberately):
- `caddy-l4` / layer4 matcher — only needed for raw TCP/UDP enforcement; not used.
- `realip` — superseded by Caddy's native `trusted_proxies` + `client_ip_headers` (≥2.7).
- Coraza or other WAFs — CrowdSec AppSec already covers WAF; don't stack two.

## Image

```
ghcr.io/loukaniko85/caddy:latest
ghcr.io/loukaniko85/caddy:2.11.9
```

- `:latest` rebuilt on every push to `main` **and** weekly (Mon 06:00 UTC cron)
  to pick up upstream Caddy/plugin updates.
- Pin `:2.11.9` in a compose file if you prefer stability over freshness;
  bump the `CADDY_VERSION` ARG to upgrade the base.

## Verify the image

```bash
docker run --rm --entrypoint caddy ghcr.io/loukaniko85/caddy:latest version
docker run --rm --entrypoint caddy ghcr.io/loukaniko85/caddy:latest list-modules \
  | grep -E 'dns\.|crowdsec|appsec|cloudflare|ratelimit|transform'
```

Expected: Caddy v2.11.9, `dns.providers.cloudflare`, `http.handlers.crowdsec`,
`http.handlers.appsec`, `http.ip_sources.cloudflare`, ratelimit + transform modules.

## Host wiring (summary)

The homelab host runs this image with a JSON config (persisted from the
adapted/patched live config — `default_sni` and tag-based cert selection
have no Caddyfile equivalent). Key settings the image enables:

- `trusted_proxies` (cloudflare ranges) + `client_ip_headers: [CF-Connecting-IP, X-Forwarded-For]`
  so logs and the bouncer see real client IPs.
- Global `crowdsec { api_url, api_key, appsec_url }` block; `crowdsec appsec`
  handlers first on protected routes (whoami-style open routes skip them).
- JSON access logging to a file CrowdSec acquires (`type: caddy`).
- IP-SAN self-signed cert + tunnel `noTLSVerify` for cloudflared's no-SNI,
  dial-by-IP origin handshake.
