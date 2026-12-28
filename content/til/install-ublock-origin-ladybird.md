---
title: "Install uBlock Origin and Proton Pass in the Ladybird browser"
date: 2026-12-28
tags: ["browser", "extensions"]
draft: false
---

Ladybird has had extension support since 2026.51.0 (16 Dec 2026), and still no
extension store, so extensions are sideloaded from a signed `.xpi`. These are
two the project names in its release notes: uBlock Origin and Proton Pass.

Update first; older builds have no Extensions menu:

```bash
flatpak update
```

Download the add-ons in another browser or with curl, because downloading an
`.xpi` inside Ladybird has been unreliable. Take the Firefox builds, not the
Chromium ones: a Chrome extension whose background is only a service worker is
rejected by Ladybird.

uBlock Origin (pin the version; bump it when uBlock releases):

```bash
curl -L -o ~/Downloads/uBlock0.firefox.signed.xpi \
  https://github.com/gorhill/uBlock/releases/download/1.78.2/uBlock0_1.78.2.firefox.signed.xpi
```

Proton Pass (Mozilla's "latest" link, so no version in the URL to maintain):

```bash
curl -L -o ~/Downloads/proton-pass.xpi \
  https://addons.mozilla.org/firefox/downloads/latest/proton-pass/latest.xpi
```

Install each the same way: Ladybird menu, Extensions, Install from file, pick
the `.xpi`, Add. On `about:extensions` tick Enabled, and the private-window box
too, since extensions are off in private windows by default. Open uBlock's
Options once and update the filter lists; sign in to Proton Pass from its popup.

Gotchas:

- If the file picker greys out `.xpi` files, rename to end in `.zip`; the
  contents are identical.
- Ladybird's built-in Content blocking (Settings, Content blocking) is separate
  machinery, not an extension, and it does not clash with uBlock. Both being on
  just means EasyList and EasyPrivacy get parsed twice. I turn the built-in
  switch off once uBlock is in, so there is one dashboard to manage and one
  per-site off-switch to remember.
- Extensions do not auto-update. Re-download the `.xpi` when a new release
  lands and install over the old one.
- Extensions do not run in private windows until you allow it per extension.
- Proton Pass popups were clipped on older builds (issue 19701, fixed in
  2026.52.1); update before reporting it broken.
- Password managers in an alpha browser: the vault is end-to-end encrypted, but
  I keep my main logins in a mature browser until Ladybird settles.
- Still an alpha: expect breakage. Report sites that break from the menu item
  in the browser.

Environment: Ladybird 2026.52.1, uBlock Origin 1.78.2, Proton Pass 1.46.0;
macOS self-updating build and the Flatpak on Debian 13 (trixie).
