# rls-web-proxy

Lightweight Vercel reverse proxy and TLS termination layer for the Rabha Literary Society (PDUAM, Amjonga) digital platform (`https://rls.pduamamjonga.ac.in`).

- All application logic, D1, KV, R2, and authentication run on Cloudflare Workers (`rls-web` via `https://fallback.rls.dpdns.org`).
- Zero application frameworks, zero runtime dependencies, and zero serverless functions.
