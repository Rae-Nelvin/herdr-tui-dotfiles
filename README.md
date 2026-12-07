# Herdr TUI dotfiles

Tracks intentional Herdr **TUI** configuration (`~/.config/herdr/`).
Opencode configs are intentionally excluded.

## Layout

Repo root maps to `~/.config/herdr/`:

```
config.toml -> ~/.config/herdr/config.toml
```

## Restore

```sh
cp config.toml ~/.config/herdr/config.toml
```

## Current state

- `[keys]`: `next_workspace = "alt+n"`, `previous_workspace = "alt+p"`,
  `next_agent = "alt+shift+n"`, `previous_agent = "alt+shift+p"`,
  plus `prefix+K` -> `herdr-bar.open` command bar.
- `plugins.json` and `plugins/` (binaries, absolute paths) are NOT tracked;
  reinstall with `herdr plugin add ...`.
- Runtime state NOT tracked: `session.json` (workspaces/tabs/cwds),
  `*.log`, `*.sock`, `.plugins.lock`.
