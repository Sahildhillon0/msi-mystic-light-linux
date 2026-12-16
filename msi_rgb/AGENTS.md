# msi_rgb/ - PACKAGE KNOWLEDGE BASE

**Generated:** 2026-12-11T09:09:41Z
**Commit:** 18a9d71
**Branch:** windows

## OVERVIEW
The only importable package: OpenRGB client, direct HID backend, frame engine, effects, state, config, runtime and the two front ends. It earned this file: 13 modules, an `__init__.py` boundary, >30 symbols, >10 exports, and every other directory feeds into it.

## MODULES
| Module | Role | Imports |
|--------|------|---------|
| `color` | colour math, `PRESETS`, `DEFAULT_LEDS` | none (leaf) |
| `config` | `KNOWN_BOARDS`, `load_config`, `zone_label` | none (leaf) |
| `runtime` | pidfile, systemd unit, login restore | none (leaf) |
| `effects` | 20 pure effects, `EFFECTS`, `BY_ID` | color |
| `state` | `Layer`, `Lighting`, profiles, persistence | color, effects |
| `sdk` | OpenRGB wire client, `connect()`, `backend_name()` | direct (lazy) |
| `direct` | hidapi HID backend, same surface as `OpenRGB` | color, sdk |
| `engine` | 30 fps frame pump, `log()` | color, sdk |
| `diagnose` | report text for doctor and panel | engine, sdk, state, cli (lazy) |
| `cli` | `msirgb` command dispatch | color, sdk, effects, runtime, state |
| `gui` | GTK4 panel, `RGBApp`, `--self-test` | diagnose, effects, runtime, state, color, config, engine |
| `__init__` | `__version__`, re-exports `OpenRGB`, `SDKError` | sdk |
| `__main__` | `python -m msi_rgb [gui]` dispatcher | cli, gui (lazy) |

## DATA FLOW
- `sdk.connect()` returns either `OpenRGB` or `Direct`; both expose `load_devices()`, `update_leds()`, `update_zone_leds()`, `resize_zone()`.
- `Engine` owns the connection and the frame pump. Each tick: `Layer.frame()` → effect → per-zone colours → one `update_leds()` only when the frame changed. It resizes a zone when a layer's LED count differs.
- Static CLI writes (`zone`, `all`, `off`, `rainbow`) call `api.update_zone_leds` directly, bypassing `Engine`. `play`, `effect` and `profile` go through `run_lighting` → `Engine`.
- GUI writes only through `engine.set_layer` / `set_master`; on shutdown it saves lighting and starts the background player.
- Persistence: `state.save_lighting` writes `{lighting, settings, profile}`; the GUI debounces it via `_schedule_save`. `Direct.close()` caches counts and colours to `direct.json` because the board cannot be read back.

## CONVENTIONS
- Keep the backend surface identical between `sdk.OpenRGB` and `direct.Direct`; callers must not branch on backend.
- Effects stay pure: `frame(t, n, colors, speed, reverse)` returns a list of RGB tuples; brightness and master live in `Layer.frame`.
- Leaf modules (`color`, `config`, `runtime`) must stay import-free of the rest of the package.
- Protocol constants and packet layouts are copied from OpenRGB rc3, not derived; change them only against a byte-verified capture.

## ANTI-PATTERNS
- Do not have the GUI or CLI talk to the device while `Engine` is running in the same process - one writer per device.
- `Engine._pump` does not check the runtime pidfile; the one-writer guarantee is the caller's `stop_background()`.
- Do not call `load_config()` from hot helper paths (it is re-read repeatedly in `zone_label` / `default_zone_index`).
- Do not animate through `update_zone_leds`; use whole-device `update_leds`.
- In `Reader` parsing, read a field into a local before using it as a default (eager `dict.get` desync).

## HOTSPOTS
- `gui.py` (1528 lines): `RGBWindow` spans ~323-1384, ~60 methods. Touch it with the `--self-test` and `--screenshot` checks.
- `sdk.py` `Reader.mode` / `_parse_device`: the most intricate protocol code; a one-field offset error is silent.
- `direct.py`: byte-exact packets plus ctypes hidapi loading.

## COMMANDS
```bash
python -m msi_rgb --help
python -m msi_rgb effects
MSI_RGB_BACKEND=direct msirgb doctor     # after stopping openrgb-msi
msirgb-gui --self-test
python -c 'import msi_rgb.direct'        # CI smoke: HID module imports
```
