---
title: "Fix paru and Discover after the Pacman 6 update"
date: 2026-11-23
tags: ["arch", "pacman", "paru", "discover"]
draft: false
---

Problem: the Pacman 6 update broke certain tools that talk to it (paru, yay and KDE Discover among them).

Fix, paru: rebuild it against the new pacman libs.

```bash
sudo pacman -S --needed base-devel
git clone https://aur.archlinux.org/paru.git
cd paru
makepkg -si
```

Fix, Discover: clear the stale PackageKit alpm state and force a refresh.

```bash
sudo rm -r /var/cache/PackageKit/alpm
sudo rm -r /var/lib/PackageKit/alpm
sudo pkcon refresh force
sudo pkcon get-updates
```

Environment: Arch Linux at the Pacman 6 transition, noted 2021, gist updated January 2024. Of historical interest if Pacman is well past 6 now.
