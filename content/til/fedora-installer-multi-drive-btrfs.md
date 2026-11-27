---
title: "Multi-drive partitioning in the Fedora installer"
date: 2026-11-23
tags: ["fedora", "btrfs", "partitioning", "anaconda"]
draft: false
---

Problem: pick multiple drives in the Fedora installer and the automated partitioner lumps all free space into one big Btrfs pool for `/` and `/home`. You get separate `/boot` and `/boot/efi` partitions, but everything else is one pool across every disk, whether LVM or Btrfs.

Fix: use Custom partitioning instead of Automatic:

1. Select the drives, choose Custom partitioning, tick Encrypt my data if wanted.
2. Click the blue text at the lower left to open the advanced dialog; choose the NVMe drive there for `/boot/efi` if it is not already selected.
3. Remove mount points you do not need (anything removed is wiped when installation starts).
4. Click the blue text to create partitions automatically as a starting point; it follows the same rules as Automatic partitioning, so you now fix it up.
5. For each mount point, check the Volume section on the right: this is where you create separate Btrfs filesystems (volumes), name them, and choose which devices they sit on.
6. `/boot/efi` and `/boot` should be on the NVMe drive; the Device(s) section on the right confirms it.

Environment: Fedora installer (Anaconda), noted 2021. The installer UI shifts between releases; check against the current Installation Guide.
