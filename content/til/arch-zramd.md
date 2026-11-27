---
title: "Enable zram on Arch with zramd"
date: 2026-11-23
tags: ["arch", "memory", "zram"]
draft: false
---

Problem: wanted zram instead of swap-on-disk on Arch.

Fix: install the `zramd` package from the AUR, then enable it:

```bash
sudo systemctl enable --now zramd
```

References:
- Video: https://youtu.be/dohxv1ULcL4?t=1303
- Arch Wiki: https://wiki.archlinux.org/title/Improving_performance#zram_or_zswap

Environment: Arch Linux, noted 2021.
