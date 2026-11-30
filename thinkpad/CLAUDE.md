# CLAUDE.md — thinkpad (EndeavourOS)

Rices in this folder are built for the owner's ThinkPad: EndeavourOS, a much
weaker machine than the workstation, often on battery. **Performance is the
first design constraint here, ahead of looks.**

- Read [README.md](README.md) (performance budget, laptop features, porting
  checklist) and [specs.md](specs.md) (actual hardware) before designing or
  changing a rice here. If `specs.md` is missing, don't guess the model, RAM,
  GPU, desktop or shell. Ask the owner to run `./scripts/sysinfo.sh` on the
  ThinkPad.
- Follow the performance budget table in README.md strictly. When unsure
  whether something is too heavy, leave it out or make it opt-in, and say so.
- Every rice must handle battery, brightness, Wi-Fi, volume, lid and idle
  (lock and suspend), and touchpad. See README.md.
- Packages: check `pacman -Si` against stock Arch and EndeavourOS repos, not
  CachyOS. Never pull in AUR `-git` builds of large projects. Prefer repo
  packages, then AUR `-bin`.
- Shell snippets go into the login shell from `specs.md`: bash (`~/.bashrc`)
  on a stock EndeavourOS install.
- Don't install or configure power management (TLP, power-profiles-daemon,
  charge thresholds) from a rice installer. That's machine setup, not a rice.
- Installers should warn and ask before continuing if `/etc/os-release` `ID`
  isn't `endeavouros`.
