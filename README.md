# WinMac

![WinMac: a program window above the layers WinMac, Wine with D3DMetal, Metal and Apple Silicon](docs/images/banner.svg)

[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg)](LICENSE)

**WinMac** is a compatibility layer that runs an Xbox Series title on Apple Silicon Macs, from files you supply. The layer is a Windows program that runs under CrossOver Wine (x86-64 code through Rosetta 2). GPU work goes through WinMac's own **native Metal backend** (with Metal hardware ray tracing for replacement shaders you supply), or through Apple's D3DMetal.

**This repository contains no game files, code or assets.** You need your own copy of the title. WinMac is not affiliated with or endorsed by any developer, publisher or platform holder. See [NOTICE](NOTICE).

---

## Documentation

| Guide | What it covers |
|---|---|
| **[Tuning guide](docs/tuning.md)** | Every setting worth changing before and during play: the F10 menu, `settings.ini`, rays, memory presets, trackpad pressure, the frame-rate counter |
| **[Mac reference](docs/macos.md)** | Controls, game controllers, Wine patches, Metal and Rosetta problems and the switches that fix them |
| **[Architecture](docs/architecture.md)** | How the loader, runtime, GPU layer and shader translator fit together |
| **[Asset policy](docs/asset-policy.md)** | What may and may not be committed |
| **[Developing](DEVELOPING.md) / [Contributing](CONTRIBUTING.md)** | Building, tests, the rules for a change |

---

## Requirements

- Apple Silicon Mac - This fork deliberately optimises for M5 Air with 24 GB
- Rosetta 2 (`softwareupdate --install-rosetta`), the Xcode command line tools and [Homebrew](https://brew.sh).
- About 15 GB of free disk space. The first `./setup.sh` run takes about an hour.
- Apple's **Game Porting Toolkit 4.0 beta 3** (the `.dmg`, left unopened in `~/Downloads`). With 4.0 beta 4 the shader converter stopped on two of the title's shaders on a base M5 (`Shaders 2 left` that never reaches 0). `setup.sh` takes the newest `.dmg` in Downloads unless `GPTK_DMG` names one, so keep only beta 3 there or name it.
- An `x86_64-w64-mingw32` C compiler for the Windows side of the Metal bridge (`brew install mingw-w64`, or llvm-mingw).
- Your own copy of the title, in its original folder layout.

## Quick start

1. **Get Apple's Game Porting Toolkit** `.dmg` from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/) (any Apple account) into `~/Downloads`.
2. **Build everything**: Wine, D3DMetal, WinMac and the Metal bridge. About an hour the first time; finished steps are skipped when you run it again.
   ```bash
   ./setup.sh
   ```
3. **Point WinMac at your copy.** Setup makes `winmac.toml` from `winmac.example.toml`: set `game_dir` in it to your game folder (outside this repository). `tools/macos/winmac.sh config` shows what was read.
4. **Play on the native Metal backend** with the measured defaults:
   ```bash
   tools/macos/repro-native.sh "/path/to/<title executable>.exe"
   ```
   Or keep a log of the session in `bench-logs/<name>.log`:
   ```bash
   WINMAC_GAME_EXE="/path/to/<title executable>.exe" tools/macos/play-logged.sh mysession
   ```
5. **Let the shaders compile, then start again.** The first start translates every shader: 10 minutes or more at 1 to 15 fps, and until they are done some things (water, effects, some objects) may be missing. The frame-rate counter shows `Shaders N left · M done` with an ETA. When it reaches 0, quit and start again: later starts use the cache and run at full speed.

ONCE ALL SHADERS HAVE COMPILED, QUIT AND RESTART THE GAME

Using an AI agent? Point it at [AGENTS.md](AGENTS.md): it has the setup, the run command, the defaults and what to tell you about the first run.

`tools/macos/play-main-mac.sh "<title executable>"` alone runs the D3DMetal path, which has no Metal ray tracing.

---

# WinMac changes for a fanless M5 MacBook Air

## Active on every start (in the launcher, pushed to GitHub)

| Change | What it does | Measured effect |
|---|---|---|
| Wine audio patch (`mmdevapi`) | Fixes a spatial-audio stream that leaked when its buffer filled | Audio stutter gone |
| `WINMAC_AUDIO_PRIORITY`, `WINMAC_APU_ASYNC`, `WINMAC_DSP_ASYNC` | Audio mixer at raised priority; decoding and reverb moved off its thread | Mixer holds its rate, no dropped periods |
| `WINEMSYNC=1` | Wine's thread synchronisation done in-process instead of through the Wine server | Wine server from about 28 % of a core to about 1 % |
| `WINMAC_METAL_FAST_BUFFERS=1` | New code: buffer descriptor slots built directly from their records | Descriptor building from 11–16 ms to 2–9 ms a frame |
| `WINMAC_METAL_SHADOW_IDLE=1` | New code: shadow copies that no slot shows aren't refreshed | Small; removes idle work |

## Active only on Macs with four performance cores

| Change | What it does | Measured effect |
|---|---|---|
| `RAYON_NUM_THREADS=4` | WinMac's own worker pool capped at four threads | Stopped six idle workers spinning |
| `WINMAC_SUBRENDER_WORKERS=5` | The game's own five recording threads instead of the launcher's eight; its async compute stays on | Frame rate level; worst frames a little shorter; felt better in play |

## Built but off unless set

| Switch | What it does | Status |
|---|---|---|
| `WINMAC_AMBIENT_RESOLVE_SKIP=1` | Skips the screen-probe resolve, about 6 % of GPU time | Not yet tested on screen |
| `WINMAC_METAL_FAST_BUFFERS=verify` | Checks the fast path against the old one | Found no differences |
| `WINMAC_SYNC_PHASES=1` | Diagnostic: times the stages of descriptor building | Working |


---

## Controls (PC layout, the default)

| Input | Action |
|---|---|
| Click in the window | Capture the mouse for the camera (F8 or Option+Esc gives the cursor back; plain Esc is the pause menu) |
| Mouse / trackpad movement | Camera |
| Left / right click | Right / left trigger. While driving, **click pressure** sets the throttle |
| Two-finger click, or double click and hold | Brake while driving |
| W A S D | Move. At the wheel W is the throttle and S the brake |
| Shift / Space / F / R | A / X / Y / B |
| Tab / Q or E | Left / right shoulder |
| Left Ctrl or C / Z | Left / right stick click |
| V / Esc or P | View / Menu |
| Arrow keys | D-pad |
| I J K L | Camera from the keyboard |
| F10 | Settings menu |

`WINMAC_KEYMAP=legacy` brings back the older keyboard layout. Xbox and PlayStation pads work through SDL in Wine: see [docs/macos.md](docs/macos.md).



---

## Repository layout

| Path | What it is |
|---|---|
| `apps/winmac` | The `winmac.exe` program: commands and the run loop |
| `crates/winmac-loader` | Maps and patches the title's image and starts it |
| `crates/winmac-hle` | The console runtime: system library stand-ins, input, memory, the settings file |
| `crates/winmac-gpu` | D3D12.X to PC D3D12, and the native Metal backend in `src/metal/` |
| `crates/winmac-shader` | The shader recompiler (console GPU shaders to DXIL and Metal) |
| `crates/winmac-formats` | Texture layouts and codecs |
| `crates/winmac-game` | What is specific to the supported title build: hooks and settings fields |
| `crates/winmac-metal-host`, `crates/winmac-metal-proto` | The macOS side of the Metal bridge and its protocol |
| `shaders/replace` | The replacement-shader format and heap include (no replacements are shipped) |
| `tools/macos` | Setup, the Wine build and its patches, launchers, `metal-bridge.sh`, the test runner |

## Development

```bash
cargo test --workspace
tools/macos/test-wine.sh --workspace   # GPU tests, under Wine
```

One fix per commit, and new behaviour behind a `WINMAC_*` switch. See [DEVELOPING.md](DEVELOPING.md).

## Licence

GPL-3.0-or-later. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
