---
title: "Enable zram on openSUSE"
date: 2026-11-23
tags: ["opensuse", "memory", "zram"]
draft: false
---

Problem: wanted zram instead of swap-on-disk.

Fix:

```bash
sudo zypper install systemd-zram-service
sudo systemctl enable --now zramswap.service
```

Reference: https://www.reddit.com/r/openSUSE/comments/mfs53x/tip_enable_zram_easily/gsrxcpl/

Environment: openSUSE, noted 2021.
