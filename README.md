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

