---
title: "Edit text files with micro"
date: 2026-12-06
draft: false
description: "Config record and everyday commands for micro, the terminal text editor, and how it fits with the zsh tools on this setup."
tags: ["editor", "micro", "terminal"]
---

**Environment:** micro 2.0.15, macOS (Homebrew) here, same config shared with the Linux machines via the dotfiles repo. Stands in for Vim/Neovim: friendly keybindings (Ctrl-S, Ctrl-Q), common shortcuts, syntax highlighting, built-in help (Ctrl-G), and a plugin system.

## Install

```bash
sudo dnf install micro        # Fedora, Bazzite
brew install micro            # MacBook (Homebrew on Linux)
```

## First run

Open a file, existing or not:

```bash
micro file.txt
```

Type, then Ctrl-S to save, Ctrl-Q to quit. That is the whole pitch: it behaves like a normal editor.

## Shell wiring

From `.zshrc`:

```zsh
export EDITOR='micro'
export VISUAL='micro'
export MICRO_TRUECOLOR=1
alias zshrc='micro ~/.zshrc'
```

EDITOR and VISUAL make micro the default for git commit messages, `crontab -e` and anything else that launches an editor. MICRO_TRUECOLOR keeps the colourscheme at full colour. The alias gets you into the shell config with two letters.

## Config

Settings live in `~/.config/micro/settings.json`. Current tracked values:

```json
{
    "colorscheme": "catppuccin-mocha",
    "scrollmargin": 5,
    "softwrap": true,
    "tabsize": 2,
    "tabstospaces": true,
    "wordwrap": true,
    "parsecursor": true
}
```

Option names are the JSON keys as written: `tabsize`, not `tab-size`. `scrollmargin` keeps five lines visible past the cursor instead of scrolling hard against the screen edge.

`parsecursor` is off in micro's defaults. On it, `micro file.txt:12:5` opens the file with the cursor on line 12, column 5, instead of needing the `+12` form. That pairs neatly with rg and bat output, which is already in `file:line:col` format. `micro +3 file` keeps working either way.

`micro --options` prints every option with its default. Ctrl-G in the editor opens the built-in help.

Extra keybindings live in `~/.config/micro/bindings.json`. Currently two comment toggles:

```json
{
    "Alt-/": "lua:comment.comment",
    "CtrlUnderscore": "lua:comment.comment"
}
```

On macOS this relies on Option acting as Alt: `macos-option-as-alt = true` in Ghostty's config. Without it, the binding does not fire.

## Everyday commands

```bash
micro                        # new empty buffer, no file yet
micro file.txt               # open or create file.txt
micro a.txt b.txt            # open tabs for a.txt and b.txt
micro +3 file.txt            # jump to line 3
micro +regexp file.txt       # jump to first line matching a pattern
micro file.txt:12:5          # jump to line 12, column 5 (needs parsecursor)
micro --options              # list every option and its default
```

## Keybindings

Ctrl-G for in-editor help: the full keybinding cheat sheet, searchable.

Ctrl-E opens the command bar. The commands that matter:

```text
> help                 # help index; > help <topic> for a specific page
> help defaultkeys     # list of the default keybindings
> bind key action       # bind live, session only (not saved to bindings.json)
> set option value     # change an option live, saved to settings.json
> tabswitch <name>     # jump straight to a named tab
```

The macOS catch from micro's own docs: "By default, macOS terminals do not forward alt events and instead insert unicode characters." That is the Ghostty Option-as-Alt setting again.

Tabs switch by keyboard: `Alt-,` cycles back, `Alt-.` cycles forward.

## Workflows with the rest of the terminal

These pair micro with the tools on the [Terminal](/terminal/) page. They work as-is on any machine pulling the dotfiles repo.

### Fuzzy-open a file from anywhere

Type `micro`, space, then press Tab (the `**` trigger):

```bash
micro **<Tab>
```

fzf takes over: type fragments of the filename, Enter inserts the path, and micro opens it. Works from any directory, no `cd` needed.

### Peek first, edit second

Bat and micro complement each other: bat to read, micro to change.

```bash
cat **<Tab>      # fzf pick, bat renders it with highlighting and line numbers
```

Spot the thing you want to change? Recall the line with Up or Ctrl-R and swap `cat` for `micro`. Bat shows line numbers, and micro accepts `micro file:line:col` to land on a spot, so a numbered hit in bat or rg becomes a one-step jump in micro.

### Jump, then edit a config

The zoxide-and-micro combo for dotfile edits:

```bash
z dotfiles                     # or: zi, or Alt-C to pick a subdirectory
micro **<Tab>                  # pick the file, e.g. .config/micro/settings.json
dotfiles add .config/micro/settings.json
dotfiles commit -m "micro: tweak settings"
dotfiles push
```

Starship earns its place here: the prompt shows the dirty repo state, so uncommitted changes are visible at a glance before editing.

### Several files in tabs

From an eza listing it is easy to grab several files at once:

```bash
eza --tree ~/notes             # locate them visually first
micro notes/a.md notes/b.md    # opens as tabs inside micro
```

Move between them with `Alt-,` and `Alt-.`, or `> tabswitch <name>`.

### Recurring edits from history

History persists 50 000 entries across reboots, so editing commands become one-keystroke recalls. Edit a file you edit weekly, and next time it is Up-arrow or Ctrl-R plus a fragment of the filename. Prefix search helps too: type `micro notes/` and press Up to walk only through past micro commands starting with that.

### Not set up yet

No live preview pane inside fzf (bat rendering the highlighted file while picking). That needs a `FZF_DEFAULT_OPTS` preview setting in `.zshrc`, which is not in the tracked config (checked against the live file on 6 Dec 2026). If previewing becomes constant, that is the natural next addition.

**Related:** [Terminal](/terminal/) and [Portable zsh: guarded tools](/configs/portable-zshrc-guarded-tools/)
