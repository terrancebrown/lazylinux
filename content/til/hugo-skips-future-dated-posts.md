---
title: "Hugo silently skips posts dated in the future"
date: 2026-12-06
tags: ["hugo", "cloudflare-pages"]
draft: false
---

Published a post, pushed to main, Cloudflare Pages rebuilt, and the page 404-ed.
The nav link pointed at it, `draft: false` was set, and `hugo list all` even
showed the page with its correct permalink. Clean build, no warnings, no page.

Cause: I had set a timestamp in the front matter to control same-day ordering
among posts, and picked times a few hours ahead of the clock. Hugo does not
build future-dated content by default, and it does not mention that it skipped
anything.

Proof it was the date:

```bash
hugo --buildFuture
```

With that flag the missing page appeared in `public/`. So the fix was simply to
backdate the posts before the current time and push again.

Lessons:

- A post can be unpublished by its date just as effectively as by
  `draft: true`, and far more quietly. `draft` is at least listed by
  `hugo list drafts`; a future date hides from both that and the build output.
- Never use future timestamps to order posts. Plain dates with `weight` in
  front matter do the job without risking suppression, or just accept title
  order within a day.
- When a page mysteriously vanishes, compare the front matter date against the
  system clock before suspecting themes, layouts or the deploy pipeline. It is
  the cheapest possible cause to rule out.
