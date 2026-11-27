---
title: "Install earlyoom"
date: 2026-11-23
tags: ["memory", "oom", "earlyoom"]
draft: false
---

Problem: when memory runs out, the desktop freezes long before the OOM killer acts. earlyoom kills the offending process early instead.

Fix on Arch:

```bash
sudo pacman -S earlyoom
sudo systemctl enable --now earlyoom
```

Fix on openSUSE:

```bash
sudo zypper install earlyoom
sudo systemctl enable --now earlyoom
```

Website: https://github.com/rfjakob/earlyoom

Environment: noted on both distros in 2021. One note for both because the fix is identical apart from the package manager.
