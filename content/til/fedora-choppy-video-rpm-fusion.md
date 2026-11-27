---
title: "Fix choppy video playback on Fedora"
date: 2026-11-23
tags: ["fedora", "video", "rpm-fusion"]
draft: false
---

Problem: certain videos on YouTube and Udemy play choppy on a stock Fedora install. Stock Fedora ships without the codecs those streams want, because of patent horseshoes.

Fix: install `ffmpeg-libs` from the RPM Fusion repositories (RPM Fusion must already be enabled), then:

```bash
sudo dnf install ffmpeg-libs
```

Environment: Fedora Workstation, noted 2021. Still the standard answer on current Fedora releases.
