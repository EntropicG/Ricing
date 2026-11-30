# CLAUDE.md — workstation (CachyOS)

Rices in this folder are built for the owner's main desktop: CachyOS,
Hyprland (Lua config), SDDM, fish. It's the powerful machine.

- Read [README.md](README.md) (CachyOS notes) and [specs.md](specs.md)
  (actual hardware) before designing or changing a rice here. If `specs.md`
  is missing, don't invent GPU or monitor details. Ask the owner to run
  `./scripts/sysinfo.sh` on the workstation.
- Effects are allowed, but put heavy ones (blur, animated wallpapers, long
  animations) behind clearly commented settings or installer flags, so the
  rice can be slimmed down for the ThinkPad later.
- If the GPU in `specs.md` is NVIDIA, check the current Hyprland docs for the
  environment variables and settings NVIDIA needs.
- When a rice needs a package that comes from a CachyOS repo, note in the
  rice README that it may be AUR-only on plain Arch and EndeavourOS.
- Shell snippets go into `~/.config/fish/config.fish` in a marked block.
  CachyOS's own fish preset must keep working.
- Installers should warn and ask before continuing if `/etc/os-release` `ID`
  isn't `cachyos`.
