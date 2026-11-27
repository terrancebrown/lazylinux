---
title: "Fix *.local name resolution on Arch"
date: 2026-11-23
tags: ["arch", "dns", "mdns", "permissions"]
draft: false
---

Problem: could not resolve the hostname of my Raspberry Pi NAS (`openmediavault.local`) on Arch. Extremely frustrating, and nothing about the network was wrong.

Fix: the permissions on `/etc/nsswitch.conf` were somehow wrong. Resetting them sorted it out:

```bash
sudo chmod 644 /etc/nsswitch.conf
```

Expected state afterwards:

```
-rw-r--r-- 1 root root 312 Sep  2 16:30 nsswitch.conf
```

Also important: use `mdns4_minimal` instead of `mdns_minimal` in `nsswitch.conf` to speed up name resolution.

References:
- https://linoxide.com/chmod-command/
- https://wiki.archlinux.org/title/File_permissions_and_attributes

Environment: Arch Linux, noted 2021.
