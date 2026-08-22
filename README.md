# git-sync

A tiny Bash CLI to pull before you open Obsidian/RetroArch and push after you
close them, across macOS, Windows, and Android (Termux). Each synced
directory is its own git repo with a GitHub remote already configured — this
tool just wraps `git fetch`/`pull --ff-only` and `git add`/`commit`/`push`
with clear failure messages, and never auto-resolves conflicts.

## Install

1. Make sure `bin/git-sync` is executable (`chmod +x bin/git-sync`).
2. Put `bin/` on your `$PATH`, e.g.:
   - Symlink: `ln -s "$(pwd)/bin/git-sync" ~/.local/bin/git-sync` (or `~/bin`,
     or `$PREFIX/bin` on Termux).
   - Or add to your shell rc: `export PATH="$PATH:/path/to/android-git-auto-syncer/bin"`.

## Configure

Copy the example config and edit it:

```sh
mkdir -p ~/.config/git-sync
cp git-sync.conf.example ~/.config/git-sync/config
```

Each line maps a short name to the **absolute path** of a repo:

```
obsidian=/absolute/path/to/obsidian-vault
retroarch=/absolute/path/to/saves
```

Absolute paths are required — the tool may be invoked from any working
directory (e.g. a Termux widget/shortcut), so relative paths aren't reliable.

You can point at a different config file with `$GIT_SYNC_CONFIG` instead of
using the default `~/.config/git-sync/config`.

### Finding the absolute path

- **Termux (Android)**: `cd` into the repo directory under `~/storage/...`
  and run:

  ```sh
  readlink -f .
  ```

  `~/storage/...` is a symlink into Android's shared storage; `readlink -f`
  resolves it to the real path (something like
  `/storage/emulated/0/Obsidian/obsidian-vault` or a path under
  `/data/data/com.termux/files/home/storage/...`). Use that resolved path in
  the config, not the `~/storage/...` form.

- **macOS / Windows (Git Bash/WSL)**: `cd` into the repo directory and run:

  ```sh
  pwd
  ```

  Paste that output directly into the config.

## Usage

```sh
git-sync pull <name>      # fetch + fast-forward pull one repo
git-sync push <name>      # commit any local changes and push one repo
git-sync status <name>    # quick git status for one repo
git-sync <cmd> --all      # run pull/push/status across every configured repo
```

Typical workflow:

```sh
git-sync pull obsidian     # before opening Obsidian
# ... use Obsidian ...
git-sync push obsidian     # after closing Obsidian
```

## Conflicts

`pull` only fast-forwards (`git pull --ff-only`). If history has diverged or
there's a conflict, the command stops and prints the repo path so you can
resolve it manually with plain `git` commands. `push` never force-pushes: if
the remote has commits you don't have, it stops and tells you to `pull`
first.

## Steam Deck (Zenity GUI wrappers)

`git-sync` is a CLI tool, but Steam Deck Game Mode has no terminal — you tap
a shortcut and need a GUI result. `bin/git-sync-gui` wraps any `git-sync`
command with [Zenity](https://help.gnome.org/users/zenity/stable/) dialogs:
a pulsating progress dialog while it runs, then a scrollable dialog showing
the captured output, titled "OK" or "FAILED".

```sh
git-sync-gui <pull|push|status> <name>
```

For convenience, `bin/` also has three thin wrappers preconfigured for the
`retroarch` repo, meant to be added directly as Steam shortcuts (one tap =
one action):

- `bin/git-sync-status-retroarch`
- `bin/git-sync-pull-retroarch`
- `bin/git-sync-push-retroarch`

Each just `exec`s `git-sync-gui` with the right arguments, resolving its own
location via `dirname "$0"` — so it needs `git-sync-gui` to live alongside
it in the same `bin/` directory. Copy the whole `bin/` directory to the
Deck (not just one script), make the wrapper scripts executable, and make
sure `zenity` is installed.

Steam launches shortcuts directly, without a login/interactive shell, so
`~/.bashrc` PATH changes never apply — `git-sync` won't be found even if it
works fine from Konsole. `git-sync-gui` works around this by preferring the
`git-sync` binary that lives next to it in `bin/` and only falling back to
`$PATH`, so no PATH setup is required for the Steam shortcuts specifically
(only for using `git-sync` from a terminal).

To add one as a Steam shortcut: Game Mode → Library → **+** → **Add a
Non-Steam Game**, browse to e.g. `bin/git-sync-pull-retroarch`, and add it.
Repeat for status/push, or for other repo names by copying a wrapper and
changing its `pull retroarch` argument.

### Dialogs not appearing in Game Mode

Game Mode runs shortcuts under `gamescope`, a stripped-down compositor —
unlike Desktop Mode, the launched process doesn't always inherit
`$DISPLAY`/`$WAYLAND_DISPLAY`, so `zenity` can silently fail to open a
window, with no terminal available to see why. `git-sync-gui` auto-detects
these from the running compositor sockets if they're unset, and logs every
run (including resolved DISPLAY values, dialog exit codes, and git-sync's
own exit status) to `~/.cache/git-sync-gui.log` on the Deck. If a shortcut
still doesn't show anything, check that file for what happened.
