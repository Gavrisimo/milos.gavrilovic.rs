# milos.gavrilovic.rs

Miloš's personal page.

Plain static HTML and CSS in `public/`, no build step. Deployed as a Cloudflare Worker
with static assets (see `wrangler.jsonc`) via Workers Builds on every push to `main`.

To preview locally: `python3 -m http.server 8000 --directory public` and open http://localhost:8000
