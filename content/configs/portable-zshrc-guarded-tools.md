---
title: "One zshrc, four machines: guarded tool setup"
date: 2026-12-05T22:10:00+02:00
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
            /usr/share/zsh/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh; do
  [ -f "$_zsh" ] && source "$_zsh" && break
done
unset _zsh
```

That covers `/opt/homebrew` on Apple Silicon, `/home/linuxbrew` on Linux brew, and distro packages on Debian and Fedora. Same pattern for fzf and zsh-autosuggestions.

What stays out of the shared file goes in an untracked `.zshrc.local`: brew shellenv paths, cargo, machine-specific aliases. The shared `.zshrc` sources it if present:

```zsh
[ -f ~/.zshrc.local ] && source ~/.zshrc.local
```

Bazzite gets its own treatment: immutable base, so `dnf install` does not stick. Terminal tools go in a distrobox container, the container's shell becomes zsh, and the shared config works unchanged.

Gotchas:

- fzf ships two shell scripts and both need loading: `key-bindings.zsh` (Ctrl-R fuzzy history, Ctrl-T file picker) and `completion.zsh` (`**` then Tab feeds fzf results to a command). The completion script must load after `compinit`. Point at the fzf opt dir for each, not `~/.fzf.zsh`, which the Homebrew package no longer creates.
- zsh-syntax-highlighting must be sourced last, or later plugins wrap it and highlighting breaks.
- Guarded lines hide typos: if a tool is installed but silent, check `command -v` by hand before blaming the guard.
- History behaviour syncs, history contents do not. Each machine builds its own `~/.zsh_history`.

Full setup and the per-machine install table live in the repo README: https://github.com/terrancebrown/dotfiles
