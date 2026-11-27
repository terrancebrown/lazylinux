---
title: "Enable colour emoji globally on Arch with fontconfig"
date: 2026-11-23
tags: ["arch", "fonts", "fontconfig", "emoji"]
draft: false
---

Problem: emoji would not render in browsers on Arch, no matter what fonts were installed. Fontconfig's shipped configs (45-generic.conf, 60-generic.conf) and just installing Noto Color Emoji are not enough to enable colour emoji globally.

Fix, easy route: install the AUR package `noto-color-emoji-fontconfig`, which sets up the config for you.

https://aur.archlinux.org/packages/noto-color-emoji-fontconfig

Fix, manual route: create `~/.config/fontconfig/conf.d/75-noto-color-emoji.conf` mapping the emoji family and every legacy emoji family name onto Noto Color Emoji:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE fontconfig SYSTEM "fonts.dtd">
<fontconfig>
  <!-- Add generic family. -->
  <match target="pattern">
    <test qual="any" name="family"><string>emoji</string></test>
    <edit name="family" mode="assign" binding="same"><string>Noto Color Emoji</string></edit>
  </match>

  <!-- Final fallback for the default families. -->
  <match target="pattern">
    <test name="family"><string>sans</string></test>
    <edit name="family" mode="append"><string>Noto Color Emoji</string></edit>
  </match>
  <match target="pattern">
    <test name="family"><string>serif</string></test>
    <edit name="family" mode="append"><string>Noto Color Emoji</string></edit>
  </match>

  <!-- Legacy family names still floating around. -->
  <match target="pattern">
    <test qual="any" name="family"><string>Android Emoji</string></test>
    <edit name="family" mode="assign" binding="same"><string>Noto Color Emoji</string></edit>
  </match>
  <match target="pattern">
    <test qual="any" name="family"><string>Twemoji</string></test>
    <edit name="family" mode="assign" binding="same"><string>Noto Color Emoji</string></edit>
  </match>
  <match target="pattern">
    <test qual="any" name="family"><string>EmojiSymbols</string></test>
    <edit name="family" mode="assign" binding="same"><string>Noto Color Emoji</string></edit>
  </match>
  <match target="pattern">
    <test qual="any" name="family"><string>Symbola</string></test>
    <edit name="family" mode="assign" binding="same"><string>Noto Color Emoji</string></edit>
  </match>
</fontconfig>
```

Test: look for the fox emoji in the title bar on https://addons.mozilla.org/en-US/firefox/addon/bitwarden-password-manager/

Environment: Arch Linux, noted 2021, gist updated January 2024.
