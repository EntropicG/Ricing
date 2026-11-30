# Workstation — CachyOS

The main machine and the more powerful of the two. Rices built here can
afford the eye candy: blur, shadows, animations, animated wallpapers.

## At a glance

| | |
|---|---|
| OS | CachyOS (Arch-based) |
| Role | Main desktop, daily driver |
| Performance | High: effects are fine |
| Desktop | Hyprland (Lua config, 0.55 and newer) |
| Login screen | SDDM |
| Shell | fish |
| AUR helper | paru / yay, see [specs.md](specs.md) |
| Hardware | [specs.md](specs.md) (*not recorded yet*, see below) |

## Hardware

The full hardware list (CPU, RAM, GPU and driver, monitors with resolution,
size and pixel density, storage, installed desktop software) lives in
[specs.md](specs.md), generated on this machine. To create or refresh it, open a
terminal on the desktop (not over SSH) and run:

```bash
cd ~/Projects/Ricing
./scripts/sysinfo.sh
```

Then commit and push `workstation/specs.md` with the command it prints.

Things in `specs.md` that matter most for rices here:

- **GPU vendor and driver.** NVIDIA needs extra Hyprland environment
  settings and has had more Wayland quirks than AMD or Intel. Check this
  before writing a compositor config.
- **Monitors.** How many there are, their resolution, refresh rate and scale
  decide the bar layout, workspace rules and font sizes.
- **x86-64 level.** CachyOS uses it to pick optimised packages (v3, v4,
  znver4), so it explains why package versions can differ from the ThinkPad.

## Rices for this machine

| Rice | Status |
|---|---|
| [te-rice](te-rice/) | First version, untested on hardware |

## Performance

There's no strict budget here, but keep rices portable:

- Put heavy effects (blur, animated wallpaper, many animations) behind clearly
  marked settings or installer flags, so the rice can be slimmed down for the
  ThinkPad without a rewrite.
- Keep idle CPU use low anyway. A bar module that runs a script every second
  costs power even on a fast machine.

## CachyOS notes for rice authors

- **Extra repos.** On top of Arch's own repos, CachyOS adds repos with
  packages rebuilt for newer CPUs (`cachyos`, plus `-v3`, `-v4` or `-znver4`
  variants, depending on the CPU). They also carry some packages that are
  AUR-only on plain Arch. If a rice depends on one, say so in its README: on
  the ThinkPad that package will be an AUR build. The repos actually enabled
  are listed in `specs.md`.
- **Kernel.** CachyOS ships its own kernel (`linux-cachyos`). It doesn't
  affect rices.
- **fish is the default shell**, and CachyOS sets it up with its own preset
  config (prompt, aliases). Rices add to `~/.config/fish/config.fish` inside a
  marked block, and never replace the file or fight the preset.
- **Hyprland config is Lua.** It moved to Lua in 0.55, and `hyprland.conf`
  was dropped in 0.57. Check current Hyprland docs before writing config.

## Handy commands

```bash
pacman -Si <package>        # is it in the repos? which repo?
```

```bash
hyprctl monitors            # current monitor modes and scale
```

```bash
hyprctl reload              # re-read the Hyprland config
```
