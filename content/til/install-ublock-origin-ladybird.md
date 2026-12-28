---
title: "Install uBlock Origin in the Ladybird browser"
date: 2026-12-28
tags: ["browser", "extensions"]
draft: false
---

Ladybird has had extension support since 2026.51.0 (16 Dec 2026), and still no
extension store, so extensions are sideloaded from a signed `.xpi`. uBlock
Origin is the one the project keeps naming in its release notes.

Update first; older builds have no Extensions menu:

```bash
flatpak update
```

Download the Firefox build from uBlock's releases page (not the Chromium one:
its service-worker background is rejected by Ladybird). Do it in another browser
or with curl, because downloading the `.xpi` inside Ladybird has been
unreliable:

```bash
curl -L -o ~/Downloads/uBlock0.firefox.signed.xpi \
  https://github.com/gorhill/uBlock/releases/download/1.78.2/uBlock0_1.78.2.firefox.signed.xpi
```

Then: Ladybird menu, Extensions, Install from file, pick the `.xpi`, Add. On
`about:extensions` tick Enabled, and the private-window box too, since
extensions are off in private windows by default. Open Options once and update
the filter lists.

Gotchas:

- If the file picker greys out `.xpi` files, rename it to end in `.zip`; the
  contents are identical.
- Ladybird's built-in Content blocking (Settings, Content blocking) is separate
  machinery, not an extension, and it does not clash with uBlock. Both being on
  just means EasyList and EasyPrivacy get parsed twice. I turn the built-in
  switch off once uBlock is in, so there is one dashboard to manage and one
  per-site off-switch to remember.
- Extensions do not auto-update. Re-download the `.xpi` when a new release
  lands and install over the old one.
- Extensions do not run in private windows until you allow it per extension.
- Still an alpha: expect breakage. Report sites that break from the menu item
  in the browser.

Environment: Ladybird 2026.52.1, uBlock Origin 1.78.2; macOS self-updating
build and the Flatpak on Debian 13 (trixie).
