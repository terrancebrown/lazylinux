---
title: "Install and update the Lumo Desktop app on immutable Bazzite"
date: 2026-12-04
draft: false
description: "Installing the Lumo Desktop RPM inside a Distrobox container on Bazzite, exporting it to the host, and updating it later."
tags: ["bazzite", "distrobox", "lumo", "rpm"]
---

Following on from my [earlier TIL about the Lumo icon rendering bug](/til/xwayland-not-wayland/), which only came to light because I run Lumo Desktop in a Distrobox container, here is the full recipe: how I installed the app on immutable Bazzite 45, how I launch it under a Wayland session, and how to update it when a new release lands.

## Why a container at all?

Bazzite is an immutable, Fedora Atomic based system. The host has `rpm-ostree`, not `dnf`, and you should not layer arbitrary apps onto the base image. The clean way to run a third-party RPM is inside a Distrobox container, then export its desktop entry so the app appears in the host's application menu as if it were native.

## Install

Create a container (once):

```bash
distrobox create --name lumo --image fedora:45
distrobox enter lumo
```

Inside the container, install the downloaded RPM with `dnf`. Dnf resolves the dependencies that the container's own image does not ship, which is the whole advantage over `rpm -i`:

```bash
sudo dnf install ~/Downloads/Lumo-*.rpm
```

The home directory is shared between the container and the host, so the downloaded RPM in `~/Downloads` is reachable from inside the container without copying it anywhere.

## Export it to the host menu

Still inside the container:

```bash
distrobox-export --app lumo
```

This writes a launcher into `~/.local/share/applications/` on the host, so Lumo shows up in KDE's application menu like any other app. The app itself and all its libraries stay inside the container.

## Launch under KDE Wayland

On KDE Plasma Wayland, native window controls (minimise, maximise, close) misbehave, so I launch the app through XWayland instead by forcing the X11 backend:

```bash
Exec=/usr/bin/distrobox-enter -n lumo -- env GDK_BACKEND=x11 GTK_USE_PORTAL=1 XDG_CURRENT_DESKTOP=KDE lumo-desktop %u
```

That is the `Exec` line in my exported launcher, `~/.local/share/applications/lumo-lumo.desktop`. The three variables do the work: `GDK_BACKEND=x11` sends rendering through XWayland, `GTK_USE_PORTAL=1` routes file dialogs through the host's xdg-desktop-portal, and `XDG_CURRENT_DESKTOP=KDE` tells the toolkit to expect KDE conventions. Edit the file, then log out and back in (or run `kbuildsycoca6`) so the menu picks up the change.

The trade-off: some UI icons fail to render in XWayland mode, which is the bug I reported to Proton (ticket 5553275). Removing `GDK_BACKEND=x11` fixes the icons but breaks the window controls again, so the variable stays in place until upstream fixes one problem or the other.

## Update

Two ways, depending on what feels right at the time.

Manual, same as the install:

```bash
distrobox enter lumo
sudo dnf install ~/Downloads/Lumo-*.rpm
```

You can also clean up afterwards with `sudo dnf autoremove`, which drops packages the previous version pulled in that the new one no longer needs. Verify the running version inside the container:

```bash
rpm -q lumo
```

If you prefer one command from the host without opening an interactive shell:

```bash
distrobox-enter -n lumo -- sudo dnf install ~/Downloads/Lumo-*.rpm
```

The update replaces the older RPM rather than stacking, because the package name is unchanged; dnf treats it as an upgrade. No re-export is needed, since the exported launcher still points at the same `/usr/bin/lumo-desktop` inside the same container.

## Remove

If you ever want it gone entirely:

```bash
distrobox rm --force lumo
```

That removes the container and everything in it. The exported launcher in `~/.local/share/applications/` may linger; delete `lumo-lumo.desktop` by hand if the menu entry survives.

## Gotchas

- `distrobox` is not on `PATH` inside the container. Once you are inside, do not prefix commands with `distrobox-enter`; the `sudo dnf` lines above are meant to run bare, at the container's own prompt.
- Per-user config and logs live on the host, not in the container, because home is shared: `~/.local/share/me.proton.lumo-app/logs/lumo.log` is reachable from the host file manager, no `distrobox enter` needed.
- The container image pins to the Fedora release you created it with, so refresh it occasionally with `distrobox upgrade lumo` to pick up security updates in the base system.
- Do not run `rpm-ostree install` on the host for this; that layers the app onto the immutable base image, which defeats the point of keeping it contained.
