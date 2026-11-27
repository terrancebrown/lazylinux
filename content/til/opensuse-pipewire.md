---
title: "Switch to PipeWire on openSUSE"
date: 2026-11-23
tags: ["opensuse", "audio", "pipewire"]
draft: false
---

Problem: PulseAudio era audio; wanted PipeWire instead.

Fix:

```bash
sudo zypper install pipewire pipewire-pulseaudio pipewire-alsa
```

Zypper asks whether to deinstall PulseAudio. Answer yes.

Reference: https://www.reddit.com/r/openSUSE/comments/mijmio/switched_to_pipewire/

Environment: openSUSE, noted 2021. PipeWire is the default on current releases, so this note only matters for older installs.
