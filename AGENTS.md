# AGENTS.md

## Project

GNOME Shell extension that shows Google Antigravity (`agy`) model quota percentages and reset countdowns in the top bar, with a dropdown and Libadwaita preferences.
This repository is a fork: PRs target `dkocich/agy-usage-indicator`, and `gh` needs `--repo`.

## Stack

- GNOME Shell extension, GJS ES modules (`gi://` and `resource:///` imports), no Node or npm.
- Supported shells: GNOME Shell 45, 46, 47 (`metadata.json` `shell-version`).
- GSettings schema in `schemas/`, compiled at build time.
- Build tools: `glib-compile-schemas`, `gnome-extensions` (both used by `build.sh`).
- No test framework, no linter config, no CI workflow in the repo.

## Commands

Verified in `build.sh`, `README.md`:

- Build bundle: `./build.sh` (compiles `schemas/`, writes `agy-usage-indicator@nick-800.github.io.shell-extension.zip` to repo root)
- Install: `gnome-extensions install --force agy-usage-indicator@nick-800.github.io.shell-extension.zip`
- Enable: `gnome-extensions enable agy-usage-indicator@nick-800.github.io`
- Reload shell (README, X11 only): Alt+F2, type `r`, Enter

Not verified in this repo:

- Test: none exists. Do not claim tests pass.
- Lint: none exists.
- Wayland reload steps: not documented here.

## Directory map

```
extension.js    main indicator, menu, async agy subprocess calls
prefs.js        Libadwaita preferences window
metadata.json   extension UUID, name, shell-version, settings-schema
schemas/        GSettings schema XML (source of compiled schema)
icons/          SVG logos: claude.svg, gemini.svg, openai.svg
build.sh        schema compile + gnome-extensions pack
LICENSE         GPL-3.0-or-later
README.md       user-facing install and feature docs
```

## Conventions

- Keep the shell responsive: run `agy` through asynchronous `Gio` subprocess calls, never blocking calls on the main loop.
- Load icons as `Gio.FileIcon` from `icons/`; the top-bar logo fix in `564ca7b` shows the pattern.
- Settings keys live in the GSettings schema; read them, do not hard-code values.
- Commit messages: Conventional Commits (`feat:`, `fix:`), as in `git log`.
- Any change to `shell-version` or the schema must be reflected in `metadata.json` and `schemas/`.

## Never

- Never commit the built `*.shell-extension.zip`, `*.compiled` files, or generated schema output (already in `.gitignore`).
- Never hand-edit generated files; change the source XML and rerun `./build.sh`.
- Never commit credentials, tokens, or `agy` auth data, and never read them into a file or PR.
- Never push to `main`, and never force-push.
