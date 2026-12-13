# RLS Web Proxy

Small Vercel reverse-proxy project for the Rabha Literary Society’s official web application. The proxy forwards institutional domain requests to the Cloudflare-hosted `rls-web` application at `https://fallback.rls.dpdns.org`.

This repository contains the proxy configuration and static Vercel output only. Application routes, authentication, database access, and media storage belong to the Cloudflare projects.

## Request flow

```text
Visitor → institutional domain → Vercel proxy → fallback.rls.dpdns.org → rls-web Worker
```

`vercel.json` rewrites `/` and all other paths to the matching path on the fallback Worker origin. It also sets baseline response headers:

- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `X-Frame-Options: SAMEORIGIN`

The Worker validates forwarded host information against its trusted-origin allowlist and marks infrastructure hostnames as `noindex`. If a shared proxy secret is configured in `rls-web`, configure the proxy to send the expected `x-rls-proxy-secret` header before enabling that requirement.

## Deployment

The Vercel project serves this repository’s `public/` directory and reads `vercel.json`. Keep the project connected to the intended `main` branch in Vercel. This is a separate deployment from the Cloudflare Worker and must not be replaced by publishing the application from this repository.

There are no application dependencies or build step. Review changes to `vercel.json` carefully because they affect every path forwarded through the institutional domains.

## Verification

```sh
curl -I https://rls.pduamamjonga.ac.in/
curl -I https://fallback.rls.dpdns.org/
```

The canonical institutional site should not receive `X-Robots-Tag: noindex, nofollow`. The infrastructure fallback host should remain excluded from search indexing. The proxy should retain the baseline security headers listed above.

## Rollback

Use Vercel’s deployment history to restore a previously working proxy deployment, or revert the relevant commit and allow the connected `main` branch to redeploy.

## Security reports

Report suspected proxy vulnerabilities privately to `contact@rls.pduamamjonga.ac.in`. Do not include secrets, student records, or private documents in public issues.

## License

Original RLS-owned work in this repository is reserved; see [LICENSE](LICENSE). The proxy configuration, application, third-party components, and cultural materials may have different owners and rights.
