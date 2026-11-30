# Ricing

A home for my Linux rices. Each rice is a self-contained folder with its own
installer script, dotfiles and README — pick one, run its script, done.

**Target OS:** [CachyOS](https://cachyos.org) (Arch-based). Most rices should
work on plain Arch too.

## Rices

| Rice | Look | Stack | Status |
|---|---|---|---|
| [**te-rice**](te-rice/) | Teenage Engineering — aluminium greys, black ink, one orange accent, OP-1 knob colours. Light (OP-1 Field) and dark (OP-Z) variants. | Hyprland (Lua) · Waybar · Fuzzel · Mako · Kitty | First version, untested on hardware |

*More to come.*

## Using a rice

```bash
git clone https://github.com/EntropicG/Ricing.git
cd Ricing/<rice-name>
./<rice-name>.sh --help
```

Every rice:

- installs its own packages (repos first, AUR via `paru`/`yay` as fallback)
- backs up any file it would overwrite to
  `~/.local/share/<rice-name>/backups/<timestamp>/`
- is safe to re-run
- writes commented dotfiles, so you can tweak them by hand

Rices can share programs (e.g. two Hyprland rices both write
`~/.config/hypr/`), so installing one over another replaces the previous
look. Restore from the backups folder to go back.

## Repo layout

```
Ricing/
├── README.md          ← you are here
├── CLAUDE.md          ← conventions for Claude Code, all rices
└── <rice-name>/
    ├── <rice-name>.sh ← installer
    ├── README.md      ← what it looks like, keybinds, how to tweak
    └── CLAUDE.md      ← rice-specific notes for Claude Code
```

## Adding a new rice

1. Make a folder named after the rice (lowercase, dashes): `my-rice/`.
2. Add an installer `my-rice.sh`, a `README.md` and (optionally) a `CLAUDE.md`.
3. Follow the conventions in [CLAUDE.md](CLAUDE.md) (backups, re-runnable,
   commented dotfiles).
4. Add a row to the **Rices** table above.
