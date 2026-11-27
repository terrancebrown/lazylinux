---
title: "Install new default apps after a Fedora upgrade"
date: 2026-11-23
tags: ["fedora", "dnf", "upgrade"]
draft: false
---

Problem: after a Fedora version upgrade, the new release's default apps never arrive. The upgrade keeps your installed packages but does not add anything the new release would have installed fresh.

Fix:

```bash
sudo dnf group install workstation-product-environment
```

Environment: Fedora Workstation. Originally noted in 2021 against that era's release; worth a dry run before trusting it blindly on a current version.
