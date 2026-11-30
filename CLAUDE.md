# CLAUDE.md — Ricing (repo-wide)

This repo is a collection of Linux desktop rices. Each rice lives in its own
top-level folder and has its own `CLAUDE.md` with rice-specific notes — read
that one when working inside a rice folder.

## Owner & audience

- Target OS: **CachyOS** (Arch-based), default shell **fish**, SDDM login.
- The owner is not a software developer. Explain changes in plain language,
  keep dotfiles heavily commented so a human can tweak them, and prefer simple,
  readable shell over clever shell.

## Conventions for every rice

- **Folder:** `<rice-name>/` (lowercase, dashes) containing `<rice-name>.sh`,
  `README.md`, optionally `CLAUDE.md` and screenshots.
- **One entry point:** the installer script. Flags at minimum:
  `--help` and `--skip-packages` (rewrite dotfiles only).
- **Packages:** check with `pacman -Si`; install repo packages with
  `sudo pacman -S --needed`, fall back to `paru`/`yay` for the rest.
  Refuse to run as root (sudo only for pacman).
- **Never destroy user files:** back up anything that would change to
  `~/.local/share/<rice-name>/backups/<timestamp>/` (same relative path),
  and only when the content actually differs.
- **Idempotent:** a second run with the same options changes nothing.
- **Shared files** (`config.fish`, `.bashrc`): don't overwrite — insert a
  marked block (`# >>> <rice-name> >>>` … `# <<< <rice-name> <<<`).
- **Commented dotfiles:** every generated config explains what its settings do
  and how to change them.
- **Keep the root README's "Rices" table up to date** when adding or
  changing a rice.

## Verify before claiming it works

Software like Hyprland changes config syntax often (e.g. Hyprland moved to
Lua configs in 0.55 and dropped `hyprland.conf` in 0.57). Check current docs
for anything version-sensitive, and test in a throwaway `HOME` rather than the
real one (see the te-rice `CLAUDE.md` for a worked example).

## Commits

Small, descriptive commits, one rice per commit where possible, prefixed with
the rice name: `te-rice: fix fullscreen bind`.
