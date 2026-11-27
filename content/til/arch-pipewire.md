---
title: "Switch to PipeWire on Arch"
date: 2026-11-23
tags: ["arch", "audio", "pipewire"]
draft: false
---

Problem: moving off PulseAudio.

Fix:

```bash
sudo pacman -S pipewire pipewire-alsa pipewire-pulse lib32-pipewire
```

Remove `pulseaudio` and `pulseaudio-bluetooth`. Then reboot, re-login, or start the service directly to see the effect:

```bash
systemctl start --user pipewire-pulse.service
```

Reference: https://wiki.archlinux.org/title/PipeWire#Installation

Environment: Arch Linux, noted 2021. PipeWire is the Arch default now; kept for the removal steps.
