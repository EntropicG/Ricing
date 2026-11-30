# CLAUDE.md — Ricing (repo-wide)

This repo is a collection of Linux desktop rices for **two machines**. Each
rice lives in the folder of the machine it was built for
(`workstation/<rice-name>/` or `thinkpad/<rice-name>/`) and has its own
`CLAUDE.md` with rice-specific notes. Read that one, and the machine's
`CLAUDE.md`, when working inside a rice folder.

## The two machines

| | Workstation (`workstation/`) | ThinkPad (`thinkpad/`) |
|---|---|---|
| OS (`/etc/os-release` `ID`) | CachyOS (`cachyos`) | EndeavourOS (`endeavouros`) |
| Power | High — effects are fine | **Low — strict performance budget** |
| Shell | fish | bash on a stock EndeavourOS install; check `specs.md` |
| Login | SDDM | check `specs.md` |
| Desktop | Hyprland (Lua config) | check `specs.md` |
| AUR helper | paru / yay | yay |

**Before designing or changing a rice, read the target machine's `README.md`
and `specs.md`.** `specs.md` is generated on the machine by
`scripts/sysinfo.sh` and is the source of truth for hardware (CPU, RAM, GPU,
screen size and pixel density, battery). If it doesn't exist yet, don't guess
hardware: ask the owner to run `./scripts/sysinfo.sh` on that machine and push.

## Owner & audience

- The owner is not a software developer. Explain changes in plain language,
  keep dotfiles heavily commented so a human can tweak them, and prefer simple,
  readable shell over clever shell.
- **This repo is public.** Never commit hostnames, usernames, IP or MAC
  addresses, serial numbers, Wi-Fi names, or homelab/network details, even if
  the owner's own notes contain them.

## Conventions for every rice

- **Folder:** `<machine>/<rice-name>/` (lowercase, dashes) containing
  `<rice-name>.sh`, `README.md`, optionally `CLAUDE.md` and screenshots.
- **One entry point:** the installer script. Flags at minimum:
  `--help` and `--skip-packages` (rewrite dotfiles only).
- **Right machine:** the installer reads `ID` from `/etc/os-release`. If it
  isn't the machine the rice was built for, it warns and asks before going on
  (a heavy workstation rice can make the ThinkPad crawl).
- **Packages:** check with `pacman -Si`; install repo packages with
  `sudo pacman -S --needed`, fall back to `paru`/`yay` for the rest.
  Refuse to run as root (sudo only for pacman).
  The machines have **different repos**: CachyOS has extra repos that carry
  packages Arch only has in the AUR, so something that installs from the repos
  on the workstation may mean a long AUR compile on the ThinkPad. Never assume.
- **Never destroy user files:** back up anything that would change to
  `~/.local/share/<rice-name>/backups/<timestamp>/` (same relative path),
  and only when the content actually differs.
- **Idempotent:** a second run with the same options changes nothing.
- **Shared files** (`config.fish`, `.bashrc`): don't overwrite — insert a
  marked block (`# >>> <rice-name> >>>` … `# <<< <rice-name> <<<`). Write to
  the shell the user actually uses (the login shell in `specs.md`): fish on the
  workstation, probably bash on the ThinkPad.
- **Commented dotfiles:** every generated config explains what its settings do
  and how to change them.
- **Keep the root README's "Rices" table up to date** when adding or
  changing a rice (including the Machine column).

## Verify before claiming it works

Software like Hyprland changes config syntax often (e.g. Hyprland moved to
Lua configs in 0.55 and dropped `hyprland.conf` in 0.57). Check current docs
for anything version-sensitive, and test in a throwaway `HOME` rather than the
real one (see the te-rice `CLAUDE.md` for a worked example). Package versions
can differ between the two machines; `specs.md` lists what's installed.

## Commits

Small, descriptive commits, one rice per commit where possible, prefixed with
the machine and rice name: `workstation/te-rice: fix fullscreen bind`. Changes
to a machine's own docs use just the machine: `thinkpad: record specs`.
