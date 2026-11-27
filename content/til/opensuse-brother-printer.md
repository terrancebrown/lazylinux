---
title: "Brother printer drivers on openSUSE"
date: 2026-11-23
tags: ["opensuse", "printing", "brother"]
draft: false
---

Problem: Brother's Linux driver packages install but the printer will not print on openSUSE.

Fix: install `glibc-32bit` first, then use the drivers from Brother's website:

```bash
sudo zypper install glibc-32bit
```

The Brother driver packages are 32-bit and fail quietly without it.

Reference: https://forums.opensuse.org/showthread.php/531271-Brother-printer-driver-installs-but-can-t-print?p=2921518#post2921518

Environment: openSUSE Leap, Brother printer, noted 2021.
