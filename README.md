# lazylinux

The source for [lazylinux.xyz](https://lazylinux.xyz): short Linux notes and annotated config snippets.

## What this is

A Hugo static site using the PaperMod theme, with two content sections:

- `content/til/` — quick single-topic Today I Learned notes, roughly 300 to 500 words
- `content/configs/` — annotated config file snippets covering macOS, Bazzite, Fedora Workstation, and Debian XFCE

## Build and deploy

The site is served by Cloudflare Pages, which builds and deploys on every push to `main`.

- Build command: `hugo --minify`
- Hugo version: 0.161.1 extended, set via the `HUGO_VERSION` environment variable in Cloudflare Pages
- Theme: PaperMod, included as a git submodule under `themes/`

To build locally, clone with submodules and run Hugo:

```bash
git clone --recurse-submodules git@github.com:terrancebrown/lazylinux.git
cd lazylinux
hugo --minify
hugo server
```

## Adding a post

Posts are flat `.md` files with no date prefix on the slug:

```bash
hugo new content/til/slug.md
hugo new content/configs/slug.md
```

Front matter is YAML:

```yaml
title: "Post Title"
date: YYYY-MM-DD
tags: ["tag"]
draft: false
```
