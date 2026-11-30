# ThinkPad — EndeavourOS

The light, portable machine. It's much less powerful than the workstation and
often runs on battery, so **every rice here has to stay light**. Something
that's barely noticeable on the workstation can make this machine stutter, run
hot, or drain the battery.

## At a glance

| | |
|---|---|
| OS | EndeavourOS (Arch-based, close to plain Arch) |
| Role | Laptop: portable, battery-powered |
| Performance | Low: treat CPU, GPU, RAM and battery as scarce |
| Desktop / login screen | see [specs.md](specs.md) |
| Shell | bash on a stock EndeavourOS install, see [specs.md](specs.md) |
| AUR helper | yay (ships with EndeavourOS) |
| Hardware | [specs.md](specs.md) (*not recorded yet*, see below) |

## Hardware

The exact model, CPU, RAM, GPU, screen size and pixel density, battery health
and installed desktop software live in [specs.md](specs.md), generated on the
ThinkPad itself. To create or refresh it, open a terminal on the desktop (not
over SSH) and run:

```bash
cd ~/Projects/Ricing
./scripts/sysinfo.sh
```

Then commit and push `thinkpad/specs.md` with the command it prints.

Things in `specs.md` that matter most for rices here:

- **RAM.** With 8 GB or less, every background program counts.
- **GPU.** Almost certainly integrated graphics. Blur and big shadows are
  what it struggles with most.
- **Pixel density (PPI).** Sets the right scale and font sizes. Roughly:
  under 120 PPI → scale 1; around 140–170 PPI (e.g. a 14" 1080p panel is
  about 157) → scale 1 or 1.25 with slightly larger fonts; over 200 PPI →
  scale 1.5–2.
- **Battery health and charge thresholds.** These tell you how much runtime
  there is to protect.
- **x86-64 level.** Older ThinkPads may be `x86-64-v2`. That rules out
  software built only for newer CPUs.

## Performance budget

Rules for every rice in this folder:

| Area | Do | Avoid |
|---|---|---|
| Compositor effects | Blur **off**, shadows off (or small), plain borders. Rounded corners are fine. | Blur (the biggest GPU cost), large shadows, dimming or transparency on every window |
| Animations | Off, or few and short (≈100–200 ms) | Long, bouncy or many simultaneous animations |
| Wallpaper | One static image (hyprpaper, swaybg) | Video or animated wallpapers (mpvpaper), frequent slideshow changes, long transitions |
| Bar | Waybar with built-in modules; CPU, RAM and temperature updating every 5 s or slower | Custom script modules that run every second, lots of modules |
| Widgets | None, or a few simple ones | Widget layers (eww, AGS, Quickshell) that poll constantly |
| Terminal | foot (starts fast, uses little memory) | — kitty works, but is heavier. Use it only if the rice needs its features. |
| Launcher, notifications | fuzzel, mako (both light) | Electron or browser-based tools |
| Autostart | Only what the rice needs | Extra daemons running all the time |
| Packages | Repo packages; AUR `-bin` packages | AUR `-git` packages that compile large projects (e.g. Hyprland): very long builds on this CPU, and they repeat on every update |
| X11 desktops | No compositor, or picom with effects off | picom with blur or heavy shadows |

How to check a rice stays within budget, before and after installing it:

```bash
free -h                      # RAM used at idle
```

```bash
top -o %CPU                  # idle CPU: should sit near 0–2% with nothing open
```

```bash
cat /sys/class/power_supply/BAT0/power_now   # battery drain (µW), compare on battery
```

## Laptop features every rice must handle

The workstation doesn't need these, so they're easy to forget when porting:

- **Bar:** battery (with charging state), screen brightness, Wi-Fi, volume.
- **Keys:** brightness keys via `brightnessctl`, volume and mic-mute keys
  via `wpctl` (PipeWire). Test the Fn row.
- **Lid and idle:** closing the lid locks and suspends. On Hyprland that's
  `hypridle` + `hyprlock`. Use shorter idle times (dim → lock → screen off →
  suspend) than on the desktop.
- **Touchpad and TrackPoint:** tap-to-click, natural scrolling (owner's
  choice), disable-while-typing, and sensible TrackPoint speed.
- **Single screen:** design for the built-in panel first. An external
  monitor is optional.
- **Scale:** set from the pixel density in `specs.md` (see above).

## System setup (not part of any rice)

These belong to the machine, not to a rice. Rice installers must **not**
install or change them, but they're noted here for reference:

- **Power management:** use either `power-profiles-daemon` or `TLP`, never
  both, because they conflict. `specs.md` shows which one is running.
- **Battery charge limits:** many ThinkPads can stop charging at e.g. 80% to
  slow battery wear (`charge_control_end_threshold`, set via TLP or a small
  systemd unit). `specs.md` shows the current thresholds.

## EndeavourOS notes for rice authors

- Uses Arch's own repos plus a small `endeavouros` repo. Packages are stock
  Arch builds, with no CPU-optimised builds like CachyOS, so some packages
  that are in the repos on the workstation are AUR-only here. Always check
  with `pacman -Si <package>` on the ThinkPad.
- `yay` is the AUR helper. Installers already try `paru`, then `yay`.
- The default shell is bash. Unless `specs.md` shows a different login shell,
  rice shell snippets go in a marked block in `~/.bashrc`, not `config.fish`.
- The desktop was chosen at install time (EndeavourOS offers several), and
  `specs.md` records which one is in use.

## Rices for this machine

| Rice | Status |
|---|---|
| *None yet* | |

## Porting a workstation rice

1. Copy the rice folder from `../workstation/<rice>/` to `thinkpad/<rice>/`.
2. Strip it to the [performance budget](#performance-budget): blur and shadows
   off, animations short or off, static wallpaper, slower bar updates.
3. Consider swapping kitty for foot, and drop anything that only made sense
   with multiple monitors.
4. Add the [laptop features](#laptop-features-every-rice-must-handle):
   battery, brightness, Wi-Fi, lid and idle, touchpad.
5. Check every package with `pacman -Si` on the ThinkPad. Anything not
   found is an AUR build here; prefer a `-bin` version or a lighter
   alternative.
6. Move shell snippets from fish to bash if the ThinkPad uses bash.
7. Change the installer's machine check to expect `endeavouros`.
8. Measure idle CPU and RAM before and after (commands above), and add the
   rice to the table here and in the root README.
