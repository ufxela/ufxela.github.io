# ufxela.com

Alex Fu's personal site: blog + projects hub. Hugo static site, deployed to
GitHub Pages by GitHub Actions on push to `main`.

- Blog posts: drop a Markdown file in `content/blog/` and push.
- Project pages: drop a Markdown file in `content/projects/` and push.
- Standalone interactive projects can live in their own repos; with the apex
  custom domain on this user site, a project repo's Pages site is served at
  `ufxela.com/<repo-name>`.

Custom domain: `ufxela.com` (see `static/CNAME`). DNS: four `A` records for
`@` pointing to GitHub Pages (185.199.108.153, 185.199.109.153,
185.199.110.153, 185.199.111.153) and a `CNAME` for `www` pointing to
`ufxela.github.io`.

## License

Copyright © Alex Fu. All rights reserved. This repo and site are for viewing/reading only — no forking for reuse, scraping, text/data mining, or AI training without explicit written permission. See `LICENSE`.


## Hosting games / 3D visualizations / interactive projects

The blog is Hugo + Markdown (portable, minimal). Interactive projects are
self-contained static bundles, independent of the blog framework:

- Put the built project in `static/projects/<name>/` with an `index.html`
  entry point. Any stack works: vanilla canvas, Three.js, Babylon.js,
  Phaser, React/Vite build output, WASM, etc. Relative asset paths only.
- It is served at `https://ufxela.com/projects/<name>/`.
- Add a landing page at `content/projects/<name>.md` describing it and
  linking (or embedding via the `embed` shortcode) the bundle.
- In blog posts, embed with:
  `{{</* embed src="/projects/<name>/" title="<name>" height="640" */>}}`
- No build step is imposed: commit the built static files. Source can live
  in its own repo; only the output needs to land here.

## If GitHub Pages limits ever bite (saved 2026-12-24)

Current limits accepted: static only, no custom headers (no COOP/COEP,
so no multithreaded WASM/SharedArrayBuffer), ~1GB site / 100MB per file.
Recommended escape route, in order:
1. Cloudflare Pages for the whole site (same Hugo build): custom headers
   via `_headers` (enables COOP/COEP), Pages Functions for APIs,
   D1/KV/R2 storage, Durable Objects for realtime/multiplayer. Free tier
   generous; move DNS nameservers to Cloudflare. Also enables real bot
   management if AI-crawler blocking ever needs teeth.
2. Keep blog on GitHub Pages, put only the heavy project on a subdomain
   (e.g. game.ufxela.com) hosted on Cloudflare Pages / Fly.io / a VPS,
   linked or iframed from /projects/.
3. itch.io embed for games needing its player/community features.
Content (Markdown + static bundles) is portable to all of these unchanged.
