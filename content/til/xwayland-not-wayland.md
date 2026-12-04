---
title: "Check Whether an App Is Actually Using Wayland"
date: 2026-12-04T14:03:27+02:00
tags: ["wayland", "xwayland", "kde", "electron"]
draft: false
---

Problem: Lumo Desktop on my Bazzite box was dropping icons (the Copy button on code blocks, plus some sidebar icons), and I filed a bug report blaming native Wayland rendering. Halfway through the support correspondence I checked what the app was actually running under, and the assumption fell apart.

Diagnosis: the launch shortcut told the real story.

```bash
grep -H '^Exec' ~/.local/share/applications/lumo-lumo.desktop
```

which returned:

```
Exec=/usr/bin/distrobox-enter -n lumo -- env GDK_BACKEND=x11 GTK_USE_PORTAL=1 XDG_CURRENT_DESKTOP=KDE lumo-desktop %u
```

`GDK_BACKEND=x11` forces GTK apps through X11, which on a Wayland session means XWayland. So despite the session being Wayland, the app had never rendered natively.

Lesson: never assume the rendering path from the session type. Two ways to check what an app is really using:

```bash
# GTK apps: look for forced backends in the launcher
grep -H '^Exec' ~/.local/share/applications/*.desktop | grep -i -e gdk_backend -e ozone

# Any app: run xprop and click the window.
# If xprop sees it, the app is on X11, meaning XWayland.
xprop
```

For Electron apps, native Wayland needs `ELECTRON_OZONE_PLATFORM_HINT=wayland` (or `--ozone-platform=wayland`); absent that, they also land on XWayland.

Gotcha: that `GDK_BACKEND=x11` was in my launcher for a reason (native Wayland broke the window controls). Removing it to "fix" one bug reintroduces another, so test in a throwaway launcher first rather than editing the working one.

The underlying icon bug is still open with Proton, so this is a diagnosis note, not a cure. I will post a follow-up once it is resolved.

Environment: Bazzite host on KDE Plasma Wayland; Lumo Desktop 0.5.11 installed from RPM inside a Fedora Distrobox container and exported to the host with distrobox-export, noted 4 Dec 2026.
