---
title: "Install the Ladybird browser on Debian"
date: 2026-12-05
tags: ["flatpak", "browser"]
draft: false
---

Ladybird's alpha has no Debian package. The signed apt repos cover Ubuntu and
Fedora only, so on Debian the route is the Flatpak from Ladybird's own repo.

Install flatpak:
```bash
sudo apt install flatpak
```

Add Flathub, which supplies the KDE runtime the browser runs on:
```bash
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

Install Ladybird from Ladybird's own repository (answer y to the prompts):
```bash
flatpak install https://flatpak.ladybird.org/ladybird.flatpakref
```

Run it:
```bash
flatpak run org.ladybird.Ladybird
```

Gotchas:

- After install, flatpak warns that its export directories are not in
  `XDG_DATA_DIRS`, so the app icon may not appear in your menu until you log
  out and back in. It runs fine from the terminal meanwhile.
- A community package on Flathub uses the same app ID, `org.ladybird.Ladybird`.
  Install from one remote only or the two will clash. The flatpakref above adds
  Ladybird's official remote, so stick with it.
- Updates ride the normal `flatpak update`; the alpha is a rolling channel.
- It is an alpha: sites break and it crashes. Report breakage from the menu
  item inside the browser.

Environment: Debian 13 (trixie), flatpak 1.16.6, Ladybird 2026.49.1.
