# Dotfiles

Personal dotfiles managed with [chezmoi](https://www.chezmoi.io). They cover my MBA and my Linux machines + RPI.

## Requirements

- git
- chezmoi (installed by `install.sh` on Linux)
- MacOS: HomeBrew (`restic`, `rsync`) and Full Disk access for `/bin/bash` (needed by the launchd jobs)

## Setup

- **Linux:** `install.sh` sets zsh as the login shell, installs chezmoi (`init --apply from git@github.com:druwan/dotfiles.git`, so it needs an SSH key) and `mise`, and runs `mise install`.
- **MacOS:** `chezmoi init --apply git@github:druwan/dotfiles.git`

`README.md`, `install.sh` and `setup` are listed in `.chezmoiignore` so they never deploy

## Layout

| Path | Contents |
| :--- | :--- |
| `dot_config/alacritty` | Alacritty config (templated) and Catppuccin / Tokyo Night themes |
| `dot_config/nvim` | LazyVim overrides: options, colorscheme, LSP, extras, disabled plugins |
| `dot_config/tmux`, `starship.toml`, `git`, `mise` | tmux, prompt, git and tool versions |
| `dot_config/systemd/user` | systemd user units (Linux only) |
| `dot_local/bin` | Personal scripts, see below |
| `private_Library/LaunchAgents` | launchd agents (macOS only) |
| `.chezmoiscripts` | One-time setup scripts, e.g. the homelab-cleanup tier (Linux) |
| `dot_zshrc`, `dot_zprofile` | Shell config. `~/.privaterc` is sourced in `.zshrc` only |

> [!NOTE]
> Niri & Noctalia configs (keybinds etc.) are not in the repo yet

## Platform-specific files

`.chezmoiignore` and `{{ if eq .chezmoi.os ... }}` guards decide what is deployed where:

- macOS only: the launchd agents, `restic_home_backup`, `privaterc_sync`
- Linux only: the systemd units, `immich_library_mirror`, `paperless_media_mirror`, `homelab_cleanup` and its setup script

## Secrets (`~/.privaterc`)

The master file lives in `~/Documents/HomeServer/.privaterc`. It is never stored in this repo.

1. `privaterc_sync` copies it to `~/.privaterc` (mode 600)
2. It then rsyncs it to the hosts listed in `INCLUDED_HOSTS` (which must also be in `/etc/hosts`)
3. `.zshrc` and the restic backup script source `~/.privaterc`

## Scheduled jobs

### MacOS (launchd)

Three agents managed by chezmoi, (agents only run on MacOS):

| Label | Purpose | Log |
| --- | --- | --- |
| `com.druwan.privaterc-sync` | Syncs `.privaterc` to `~` and to the servers | `/var/tmp/privaterc-sync.log` |
| `com.druwan.restic-backup` | Daily restic backup of selected folders of `~` to the NAS | `/var/tmp/restic-home-backup.log` |
| `com.druwan.blog-sync` | Publishes S3 posts | `/var/tmp/blog-sync.launchd.log` |

Install and start them (no `sudo`):

```bash
for label in com.druwan.privaterc-sync com.druwan.restic-backup com.druwan.blog-sync; do
  launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/$label.plist
  launchctl kickstart -k gui/$(id -u)/$label
done
```

After editing a plist, `launchctl bootout gui/$(id -u)/<label>` first, then bootstrap again.

Verify (the last exit code should be 0 and the run count should go up):

```bash
launchctl print gui/$(id -u)/<label> | grep -E 'state =|runs =|last exit code'
```

### Linux (systemd user)

| Unit | Purpose | Log |
| --- | --- | --- |
| `immich-library-mirror.service` (user) | Mirrors the Immich library from the NAS to the local disk at login | `~/.local/state/immich-library-mirror.log` |
| `paperless-media-mirror.service` (user) | Same for Paperless media | `~/.local/state/paperless-media-mirror.log` |
| `homelab-cleanup.timer` (system) | Prunes images, volumes and the journal, twice a month on Thursdays at 03:00. Created by `.chezmoiscripts/run_once_after_homelab_cleanup_setup`. | `journalctl -u homelab-cleanup` |

```bash
systemctl --user enable --now immich-library-mirror.service paperless-media-mirror.service
tail ~/.local/state/immich-library-mirror.log
```

## Scripts (`dot_local/bin`)

| Script | Purpose |
| --- | --- |
| `privaterc_sync` | See Secrets above |
| `restic_home_backup` | restic backup, then `forget --prune` (7 daily, 4 weekly, 12 monthly) |
| `immich_library_mirror`, `paperless_media_mirror` | rsync mirrors of a PV on the NAS. They read the PV's NFS path with kubectl and cache it. |
| `pvc_migrate` | Migrate data between PVCs |
| `restart_cnpg_clusters` | Restart the CloudNativePG clusters |
| `kubectl_complete-cnpg` | Shell completion for the `kubectl cnpg` plugin |
| `homelab_cleanup` | Prune images, volumes and the journal (run by the systemd timer) |
| `new_note "title"` | Create a slugified markdown note in `$NOTES` and open it in nvim |
| `rename_files <dir> [--apply]` | Sanitize file names (å/ä/ö to a/o, spaces and `_` to `-`). Dry run unless `--apply` is given. |
| `yt_links [-o dir] <url>...` | Download YouTube videos as mp4 with yt-dlp (default dir `/tmp`) |

## Backups at a glance

| What | How | Where |
| --- | --- | --- |
| Laptop files | restic via launchd | NAS `/mnt/main/backups/mba`, then Cloud Sync to S3 |
| Immich library | restic CronJob in the cluster, plus a local rsync mirror on `malli` | NAS, S3, `malli` |
| Paperless media | restic CronJob in the cluster, plus a local rsync mirror on `malli` | NAS, S3, `malli` |

## Troubleshooting

- `Operation not permitted` in a launchd log: re-add `/bin/bash` to Full Disk Access (macOS upgrades reset it).
- `Bootstrap failed: 5: Input/output error`: the job is already loaded. `bootout` it first.
- `chezmoi apply` complains that a file "has changed since chezmoi last wrote it": run `chezmoi re-add <file>`.

## Misc

browser.urlbar.resultMenu.keyboardAccessible = false
