---
title: "One zshrc, four machines: guarded tool setup"
date: 2026-12-05T20:45:00+02:00
tags: ["zsh", "dotfiles"]
draft: false
---

Four machines, four operating systems: a ThinkPad X220 on Debian, a MacBook Air M2, a Bazzite gaming box, a T490 on Fedora. One `.zshrc` in the bare repo, and it has to work everywhere without per-machine edits.

The trick: guard every tool line. Check the tool exists, then wire it up. Missing tool means the line quietly does nothing.

```zsh
command -v starship >/dev/null && eval "$(starship init zsh)"
command -v zoxide  >/dev/null && eval "$(zoxide init zsh)"
```

Plugins live in different places per OS, so search the likely paths and stop at the first hit:

```zsh
for _zsh in /opt/homebrew/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh \
            /home/linuxbrew/.linuxbrew/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh \
            /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh \
            /usr/share/zsh/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh; do
  [ -f "$_zsh" ] && source "$_zsh" && break
done
unset _zsh
```

That covers `/opt/homebrew` on Apple Silicon, `/home/linuxbrew` on Linux brew, and distro packages on Debian and Fedora. Same pattern for fzf and zsh-autosuggestions. Distro paths differ more than expected: Fedora puts plugins at `/usr/share/<plugin>/` (not the Arch-style `/usr/share/zsh/plugins/`) and fzf's scripts at `/usr/share/fzf/shell/`. Check with `rpm -ql <package>` and put each real path in the loop; a missed path fails silently.

What stays out of the shared file goes in an untracked `.zshrc.local`: brew shellenv paths, cargo, machine-specific aliases. The shared `.zshrc` sources it if present:

```zsh
[ -f ~/.zshrc.local ] && source ~/.zshrc.local
```

Bazzite gets its own treatment: immutable base, so `dnf install` does not stick. Two workable routes. Homebrew on the host works because `/home` is writable on an immutable system, and that is what this setup uses, with `brew shellenv` in `.zshrc.local`. Or put the tools in a distrobox container and make its shell zsh. Either way the shared config runs unchanged; the guarded lines load whichever binaries are visible.

Gotchas:

- fzf ships two shell scripts and both need loading: `key-bindings.zsh` (Ctrl-R fuzzy history, Ctrl-T file picker) and `completion.zsh` (`**` then Tab feeds fzf results to a command). The completion script must load after `compinit`. Point at the fzf opt dir for each, not `~/.fzf.zsh`, which the Homebrew package no longer creates.
- zsh-syntax-highlighting must be sourced last, or later plugins wrap it and highlighting breaks.
- Guarded lines hide typos: if a tool is installed but silent, check `command -v` by hand before blaming the guard.
- History behaviour syncs, history contents do not. Each machine builds its own `~/.zsh_history`.

Full setup and the per-machine install table live in the repo README: https://github.com/terrancebrown/dotfiles
