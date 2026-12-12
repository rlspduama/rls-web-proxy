# rls-web-proxy

Lightweight Vercel reverse proxy and TLS termination layer for the Rabha Literary Society (PDUAM, Amjonga) digital platform (`https://rls.pduamamjonga.ac.in` and `https://rls.pduamamjonga.in`).

- All application logic, D1, KV, R2, and authentication run on Cloudflare Workers (`rls-web` via `https://fallback.rls.dpdns.org`).
- Zero application frameworks, zero runtime dependencies, and zero serverless functions.

## Architecture & Canonical Proxy Behavior

- `vercel.json` rewrites `/` and `/:path*` to `https://fallback.rls.dpdns.org/:path*` and attaches baseline security headers (`X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Frame-Options: SAMEORIGIN`).
- Vercel forwards `x-forwarded-host`, `x-forwarded-for`, and `x-vercel-id` to Cloudflare Workers.
- In `rls-web`, `resolvePublicOrigin()` validates `x-forwarded-host` against an explicit trusted allowlist, and `X-Robots-Tag: noindex, nofollow` is applied on non-canonical infrastructure hosts (`fallback.rls.dpdns.org`, `*.workers.dev`, `*.vercel.app`).
- If `PROXY_SHARED_SECRET` is configured in `rls-web`, `getClientIp()` and host-header trust require a matching `x-rls-proxy-secret` header so `x-vercel-id` cannot be spoofed.

## Deployment & Rollback

- **Deploy:** Push to the `main` branch (auto-deployed by Vercel) or run `vercel --prod` from this directory.
- **Verify:**
  - `curl -I https://rls.pduamamjonga.ac.in/` returns `200` with `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `X-Frame-Options: SAMEORIGIN`, and does **not** include `X-Robots-Tag: noindex, nofollow`.
  - `curl -I https://fallback.rls.dpdns.org/` includes `X-Robots-Tag: noindex, nofollow`.
- **Rollback:** Promote the previous deployment in the Vercel dashboard (`vercel rollback`) or revert the commit in git and push to `main`.
