---
title: "Commands"
draft: false
---

Terminal commands for reference: the ones worth knowing on any distro, one command, one line. Distro differences are in the package table below. Fixes for specific problems live in [TIL](/til/), config records in [Configs](/configs/), Arch upkeep on the [Arch maintenance](/configs/arch-maintenance/) page, and my own terminal setup on the [Terminal](/configs/terminal-setup-reference/) page.

## Getting around

```bash
pwd                  # where am I
ls -lah              # list files, human-readable sizes, hidden files included
cd ~                 # go home
cd -                 # back to the previous directory
```

## Reading files

```bash
cat file             # print a whole file
less file            # page through a file (q quits, / searches)
head -n 20 file      # first 20 lines
tail -n 20 file      # last 20 lines
tail -f file         # follow a file as it grows, good for logs
```

## Finding things

```bash
find . -name "*.conf"          # files by name, from the current directory
grep -ri "error" ./logs        # case-insensitive search inside files
which command                  # where a command's binary lives
man command                    # the manual for a command
```

## Files and directories

```bash
mkdir -p a/b/c                 # nested directories in one go
cp -r source dest              # copy recursively, directories included
mv old new                     # move or rename
rm -r dirname                  # delete a directory and its contents, no undo
ln -s target linkname          # symbolic link
stat file                      # timestamps, permissions, size
```

## Archives

```bash
tar -czf out.tar.gz dir/       # create a gzipped tarball
tar -xzf out.tar.gz            # extract one
unzip file.zip                 # zip files
```

## Permissions

```bash
chmod +x script.sh             # make executable
chmod 600 file                 # rw for owner only, usual for keys
chown user:group file          # change ownership
sudo command                   # run a command as root
```

## Users and disks

```bash
whoami                         # current user
df -h                          # disk space per filesystem
du -sh dir/                    # total size of a directory
free -h                        # memory and swap
lsblk                          # block devices and mount points
```

## Processes

```bash
ps aux                         # all running processes
htop                           # interactive process viewer
kill 1234                      # polite stop for PID 1234
kill -9 1234                   # force stop, last resort
```

## Networking

```bash
ping example.com               # basic reachability test
curl -O URL                    # download a file
ip a                           # addresses and interfaces
ss -tulpn                      # listening ports and owning processes
```

## Services and logs

```bash
systemctl status service       # is a service running
systemctl --failed             # which units failed at boot
journalctl -xe                 # recent logs with context
journalctl -u service -f       # follow one service's logs
```

## Package management

Update first, then upgrade. Installing and removing share a verb.

| Task | apt (Debian, Ubuntu) | dnf (Fedora) | pacman (Arch) | zypper (openSUSE) |
|---|---|---|---|---|
| Refresh metadata | `sudo apt update` | `sudo dnf check-update` | `sudo pacman -Sy` (rarely alone, see note) | `sudo zypper refresh` |
| Upgrade everything | `sudo apt upgrade` | `sudo dnf upgrade` | `sudo pacman -Syu` | `sudo zypper update` |
| Install | `sudo apt install pkg` | `sudo dnf install pkg` | `sudo pacman -S pkg` | `sudo zypper install pkg` |
| Remove | `sudo apt remove pkg` | `sudo dnf remove pkg` | `sudo pacman -R pkg` | `sudo zypper remove pkg` |
| Search | `apt search term` | `dnf search term` | `pacman -Ss term` | `zypper search term` |

Note: on Arch, run `sudo pacman -Syu` rather than `-Sy` alone. Refreshing the database without upgrading can leave packages out of sync, a partial upgrade, which Arch does not support.

## Terminal housekeeping

```bash
clear                          # wipe the screen
history                        # recent commands
!!                             # rerun the last command, handy with sudo
```
