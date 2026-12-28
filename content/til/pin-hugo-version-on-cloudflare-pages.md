---
title: "Pin the Hugo version on Cloudflare Pages"
date: 2026-12-28
tags: ["hugo", "cloudflare-pages"]
draft: false
---

Cloudflare Pages builds a Hugo site with whatever Hugo version you name in a
`HUGO_VERSION` environment variable. Name none and it falls back to the build
image default, which is old (0.147.7 as of Dec 2026). Pinning it explicitly is
the only way to know what will run.

Hugo and the theme are pinned in two different places:

- Hugo lives in the Cloudflare dashboard, per project and per environment:
  Settings, Variables and secrets. Production and Preview each have their own
  copy, so set both. A Preview value left behind only shows up when someone
  opens a preview, by which time it is forgotten.
- The theme is the git submodule in the repo.

A theme release can raise its minimum Hugo. Setting the Hugo pin first and
pushing the theme second is the safe order; the other way round the build fails
immediately with an error pointing at the theme's own templates.

Find the range the theme declares:

```bash
grep -n -A3 "hugoVersion\|min_version" themes/*/theme.toml themes/*/config.toml 2>/dev/null
```

Blowfish and Congo use a `[module.hugoVersion]` block with `min` and `max`;
PaperMod and Bear Blog use `min_version` in `theme.toml`.

Pick a version inside that range. If the range and the latest Hugo release do
not overlap, stay inside the theme's range and wait for the theme; being one
patch behind is cheap, a broken build is not.

Then `hugo --minify` locally and read the warnings. A line like

```
WARN  Module "blowfish" is not compatible with this Hugo version: 0.170.0/0.173.1
```

means the pin and the theme range do not overlap. The build may still succeed,
so the warning is easy to miss.

To confirm what actually built the live page, read the generator meta tag:

```bash
curl -sS https://example.com | grep -oE '<meta name="?generator"? content="[^"]*"'
```

If that disagrees with what your README says, the README is wrong.

For the theme half of the job, see [Update Hugo theme submodules](/til/update-hugo-theme-submodules/).
