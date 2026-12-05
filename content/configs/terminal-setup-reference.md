---
title: "My terminal setup: keystrokes, aliases, commands"
date: 2026-12-05T22:15:00+02:00
tags: ["zsh", "dotfiles"]
draft: false
---

A reference for the zsh setup carried in the bare dotfiles repo. The config is documented in [One zshrc, four machines](/configs/portable-zshrc-guarded-tools/); this page is the muscle-memory side: what to press, what to type, day to day. Works the same on every machine that pulls the repo.

## History

Persists across sessions and reboots (`~/.zsh_history`, 10 000 entries, duplicates pruned).

```bash
history                 # the saved list, oldest first
history 1 | tail -20    # last 20 entries
!!                      # rerun the previous command, handy with sudo
!ssh                    # rerun the most recent command starting with ssh
```

Keystrokes for recalling history:

```
Up / Down    cycle through commands starting with what is already typed;
             cursor stays put if the typed prefix has no match;
             empty prompt gives plain last-command stepping
Ctrl-R       fuzzy search of full history (fzf picker: type fragments, Enter runs)
```

## Completion

```
Tab            complete; pressing again opens a menu you arrow through
cmd ** Tab     fzf picker, feed output to the command, e.g.:
               micro ** Tab        pick any file on the machine to open
               ssh ** Tab          pick a host from ~/.ssh/config
               kill -9 ** Tab      pick a process to kill, shows PIDs
```

Case-insensitive: `rea` completes to `README.md`.

## The tools on top of the shell

```bash
z foo           # jump to the most-used directory matching foo (zoxide)
zi foo          # pick from matching directories in a fzf list
Alt-C           # fzf picker over subdirectories, cd into the choice
Ctrl-T          # fzf picker over files, inserts the path at the cursor
```

`cat` and `ls` are aliased:

```bash
cat file        # actually bat: syntax highlighting, line numbers (:n toggles)
ls              # actually eza --icons=auto
```

`tree` also comes from eza and works out of the box:

```bash
eza --tree --level=2     # two-level tree view
```

## My aliases

```bash
..              # cd ..
...             # cd ../..
reload          # source ~/.zshrc, after config edits
zshrc           # open ~/.zshrc in micro
pi              # ssh terrance@192.168.1.99
ip              # public IP address
localip         # LAN IP (Linux machines only, lives in .zshrc.local)
```

Hugo sites:

```bash
sg              # hugo server, stationerygamer
tb              # hugo server, terrancebrown
ll              # hugo server, lazylinux
lp              # cd to lekkerpage
cb              # hugo server, countingbeans
```

## Dotfiles repo

The `dotfiles` alias wraps git with the bare-repo paths; every git command works after it.

```bash
dotfiles status             # what changed
dotfiles diff               # line-by-line
dotfiles add .zshrc         # stage a specific file
dotfiles commit -m "msg"    # commit
dotfiles push               # publish to GitHub
dotfiles pull               # bring a machine up to date
dotfiles log --oneline -10  # recent history
```

Gotchas inherited from the bare-repo setup: untracked files stay hidden by design, so `status` shows only tracked changes; and prefer `dotfiles add -u` over `add -A`, which scans all of `$HOME`.

## Where things live

- `.zshrc`: shared config, synced by the repo. History, completion, keybindings, aliases, guarded tool setup.
- `.zshrc.local`: untracked, per machine. Brew paths, cargo, machine-specific aliases. Created by hand on each machine.
- `.config/micro` and `.config/starship.toml`: editor and prompt, tracked by the repo.

Config record for the repo itself: [Dotfiles: bare repo, $HOME as working tree](/configs/dotfiles-bare-repo/).
