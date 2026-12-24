---
title: "www / blog.ufxela.com (Squarespace era)"
date: 2026-12-24
draft: false
description: "www and blog subdomains still point at Squarespace; the apex domain has no DNS record."
---

As of Dec 2026, DNS for `www.ufxela.com` and `blog.ufxela.com` still points
at Squarespace (`ext-sq.squarespace.com`), while the apex `ufxela.com` has
no A record at all — which is why the root domain doesn't resolve. No
Wayback captures of the Squarespace site were found. This Hugo site replaces
that setup at the apex, with `/blog/`, `/projects/`, and `/archive/`.
