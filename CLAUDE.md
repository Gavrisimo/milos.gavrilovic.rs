# milos.gavrilovic.rs

The owner's personal page.

- Files: `public/` (index.html, 404.html, `_headers`, assets/). Config: `wrangler.jsonc`.
- Preview: `python3 -m http.server 8000 --directory public` → http://localhost:8000

## Rules

- **Pushing to `main` deploys** (Cloudflare Workers Builds). No commit or push without the owner's go-ahead.
- Keep `"workers_dev": false` and `"preview_urls": false` in `wrangler.jsonc`: those URLs bypass the zone's security rules.
- The Cloudflare zone must match the owner's other zones (same SSL/TLS, security and WAF settings). If a setting differs, list it with the exact value to set.
- Plain HTML and CSS, no build step, no frameworks.
- After a change, preview locally and check it in a browser before saying it's done.
- The keybase-site-verification TXT record on gavrilovic.rs is in use. Never flag or remove it.
