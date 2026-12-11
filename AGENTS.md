# PROJECT KNOWLEDGE BASE

**Generated:** 2026-12-11T09:09:41Z
**Commit:** 18a9d71
**Branch:** windows

## OVERVIEW
Controls MSI Mystic Light RGB hardware on Linux and Windows: a stdlib-only Python CLI plus GTK4 panel that talks OpenRGB's SDK on Linux or the board's HID interface directly on Windows.

## STRUCTURE
```
msi-mystic-light-linux/
├── msi_rgb/              # the only importable package (see msi_rgb/AGENTS.md)
│   └── spoof/            # dmi_spoof.c: LD_PRELOAD shim that spoofs the board name
├── packaging/windows/    # PyInstaller spec, Inno Setup, Windows entry scripts
├── systemd/              # user unit templates with @BINDIR@ placeholders
├── share/                # .desktop launcher template
├── tools/                # icon generators (SVG, ICO) used by install.sh and CI
├── install.sh            # per-user installer (no root): builds shim, writes launchers
└── pyproject.toml        # setuptools metadata; console scripts; flake8 table (inert)
```

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|
| Change a CLI command | `msi_rgb/cli.py` | static writes bypass Engine |
| Change the panel | `msi_rgb/gui.py` | 1528 lines, one `RGBWindow` hotspot |
| Protocol / backend | `msi_rgb/sdk.py`, `msi_rgb/direct.py` | OpenRGB wire vs HID |
| Animation | `msi_rgb/engine.py`, `msi_rgb/effects.py` | 30 fps pump + pure effects |
| Board names / labels | `msi_rgb/config.py` | `KNOWN_BOARDS`, exact-match |
| Installer / units | `install.sh`, `systemd/*.in` | templates rendered by install |

## CODE MAP
Refs = number of `msi_rgb` modules importing it.

| Symbol | Type | Location | Refs | Role |
|--------|------|----------|------|------|
| color | module | `msi_rgb/color.py` | 6 | colour math leaf; `PRESETS`, `DEFAULT_LEDS` |
| sdk | module | `msi_rgb/sdk.py` | 5 | OpenRGB client; `connect()`, `backend_name()` |
| state | module | `msi_rgb/state.py` | 3 | `Layer`, `Lighting`, profiles, persistence |
| effects | module | `msi_rgb/effects.py` | 3 | pure `f(t, n, colors, speed, reverse)` |
| engine | module | `msi_rgb/engine.py` | 3 | frame pump; the writer in play mode |
| config | module | `msi_rgb/config.py` | 2 | board table, `load_config`, zone labels |
| runtime | module | `msi_rgb/runtime.py` | 2 | pidfile, systemd unit, login restore |
| cli | module | `msi_rgb/cli.py` | - | `msirgb` commands; `main()` |
| gui | module | `msi_rgb/gui.py` | - | GTK4 panel; `--self-test`, `--screenshot` |
| direct | module | `msi_rgb/direct.py` | - | HID backend, same surface as `OpenRGB` |

## CONVENTIONS
- Flat layout: the package sits at the repo root, no `src/`; pyproject pins `packages = ["msi_rgb"]`.
- Zero runtime deps. GTK4/PyGObject is only the optional `[gui]` extra and cannot come from pip; `install.sh` checks it at runtime.
- Two install paths that do not agree: pyproject console scripts vs `install.sh`'s own shims in `~/.local` that `sys.path.insert` a copied tree. Linux uses `install.sh`.
- Backend choice lives in `sdk.connect()`: `MSI_RGB_BACKEND` overrides; direct on win32, OpenRGB elsewhere. Callers never branch on backend.
- Config dir `~/.config/msi-rgb/`: `config.json`, `profiles.json`, `lighting.json`, `direct.json`, `msirgb.log`.
- Board key is the DMI `board_name` without the `MSI ` prefix, matched exactly against `KNOWN_BOARDS`.

## ANTI-PATTERNS (THIS PROJECT)
- Never stream `UPDATEZONELEDS` for animation: OpenRGB writes it synchronously (~20 ms); animate with `update_leds()` (whole device, coalesced).
- Only one writer may drive the LEDs. Any new writer must call `runtime.stop_background()` first (cli writes, GUI boot and doctor do).
- Do not derive the direct HID packets: they are copied byte-exact from OpenRGB rc3 and guarded (`assert len(CONFIG) == 290`).
- In the SDK parser, never inline `r.u32()` as a `dict.get()` default: it is evaluated eagerly and desyncs the parse by one field.
- Never split the shim's DMI path on the last `/` and compare a slash-containing suffix to the basename.
- `MSI_SPOOF_BOARD_NAME` must be quoted in the unit (spaces) and holds the board name without the `MSI ` prefix.
- Do not use onefile for Windows packaging: the panel re-spawns itself as `MSI Mystic Light.exe play`.
- Editing the repo does not change the installed copy: re-run `./install.sh` (or copy `msi_rgb/` to `~/.local/lib/msi-rgb` and clear `__pycache__`).

## UNIQUE STYLES
- Lazy imports break cycles: cli→engine, diagnose→cli, sdk→direct.
- Effects are pure functions returning a frame list; `Layer.frame` applies brightness, speed and reverse.
- The GUI never writes the board directly: it sets Engine layers/master and hands off to the player on shutdown.

## COMMANDS
```bash
./install.sh                    # install/refresh ~/.local and enable user units
msirgb doctor                   # is the board visible to OpenRGB?
msirgb list                     # zones, labels, LED counts
msirgb zone 3 --color ff0000
msirgb-gui --self-test          # panel: tabs, effects, picker (needs a display)
msirgb-gui --screenshot out.png
python -m msi_rgb --help        # CI smoke path
systemctl --user status openrgb-msi msirgb-lighting
gcc -shared -fPIC -O2 -Wall -o ~/.local/lib/msi-rgb/dmi_spoof.so msi_rgb/spoof/dmi_spoof.c -ldl
```
There is no test suite, Makefile or lint script. CI is `.github/workflows/windows.yml` (MSYS2 → PyInstaller → Inno Setup); its "tests" are smoke runs.

## NOTES
- The board exposes only `Direct` mode (`num_colors == 0`): the host must push every frame.
- OpenRGB 1.0rc3's CLI cannot parse options with values, hence the SDK client.
- Zone LED counts start at 0 and need `ResizeZone` before colours do anything.
- `gui.py` is 1528 lines with one ~1060-line `RGBWindow` class: the hotspot.
- `config.default_zone_index` calls `load_config()` twice and computes an unused `cfg_labels`.
- The Windows HID path has never run against real hardware (as of the v0.3.0 handoff).
