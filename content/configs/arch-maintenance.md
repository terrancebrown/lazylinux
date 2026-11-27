---
title: "Arch maintenance routine"
date: 2026-11-23
tags: ["arch", "maintenance", "pacman"]
draft: false
---

The regular Arch upkeep commands, in one place so future me stops reconstructing them from browser history.

## Update

```bash
sudo pacman -Syu
```

## Merge pacnew files

```bash
sudo DIFFPROG=kompare pacdiff
```

## AUR updates (paru)

```bash
paru -Sua
```

## Health checks

```bash
systemctl --failed
sudo journalctl -p 3 -xb
```

## Cache and orphans

```bash
sudo pacman -Scc        # pacman cache
paru -Scc               # paru cache
yay -Yc                 # unwanted dependencies
pacman -Qtdq            # list orphans
sudo pacman -Rns $(pacman -Qtdq)  # remove orphans
```

## Journal and home cache

```bash
sudo journalctl --vacuum-time=2weeks
rm -rf .cache/*
```

## Check the original install date

```bash
head -n 1 /var/log/pacman.log
```

Reference: https://www.reddit.com/r/archlinux/comments/mr0bs9/how_old_is_your_arch_installation/

Environment: Arch Linux, noted 2021, gist updated January 2024.
