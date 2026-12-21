# SmoothPan

[![Latest release](https://img.shields.io/github/v/release/leomaresc/SmoothPan-Dwarf-Fortress?label=latest%20release)](https://github.com/leomaresc/SmoothPan-Dwarf-Fortress/releases)
[![Dwarf Fortress 53.18](https://img.shields.io/badge/Dwarf%20Fortress-53.18-b8860b)](https://github.com/DFHack/dfhack/releases/tag/53.18-r1)
[![DFHack 53.18-r1](https://img.shields.io/badge/DFHack-53.18--r1-blue)](https://github.com/DFHack/dfhack/releases/tag/53.18-r1)
[![Maintenance fork](https://img.shields.io/badge/fork%20of-Jospehty%2FSmoothPan-lightgrey)](https://github.com/Jospehty/SmoothPan-Dwarf-Fortress)

Smooth sub-tile camera pan and zoom for **Dwarf Fortress**, as a [DFHack](https://github.com/DFHack/dfhack) plugin. The game still simulates on integer tile coordinates (`window_x` / `window_y`); SmoothPan applies the fractional offset only at render time and compensates mouse input, so designation, hover and UI clicks stay aligned with what you see on screen — while the HUD stays put.

![SmoothPan on Dwarf Fortress 53.18 (DFHack 53.18-r1), with DFHack's smooth-movement plugin enabled](docs/assets/smoothpan-53.18-demo.gif)

> [!IMPORTANT]
> **This is a maintenance fork.** The original project, [Jospehty/SmoothPan-Dwarf-Fortress](https://github.com/Jospehty/SmoothPan-Dwarf-Fortress), last shipped build 3.25.0 against DFHack 53.16 — it was no longer built for the current Dwarf Fortress, so the plugin stopped loading on up-to-date installs. This fork exists to fix exactly that: it is ported to the current release and kept working as DF and DFHack move forward.

> [!NOTE]
> **Built with AI assistance.** The port to Dwarf Fortress 53.18, the compatibility fixes in this fork, and this README were produced with AI assistance, under human maintenance by [@leomaresc](https://github.com/leomaresc).

## Compatibility

| | |
|---|---|
| **Dwarf Fortress** | **53.18** — the latest release as of 20 December 2026 |
| **DFHack** | **53.18-r1** |
| **Plugin build (source, `main`)** | **3.26.3** |
| **Latest published release** | [v1.3.3](https://github.com/leomaresc/SmoothPan-Dwarf-Fortress/releases/tag/v1.3.3-linux) (build 3.26.3) — `v1.3.3-linux` / `v1.3.3-windows` |

Build 3.26.3 fixes the black-trail artefacts that appeared when DFHack's `smooth-movement` plugin was enabled at the same time - including during zoom transitions: one-cell map fills and interpolated sprites now receive the same pan shift and zoom transform as tile blits.

> [!WARNING]
> DFHack plugins are version-locked. Older SmoothPan builds (for DFHack 53.16 or older) will **not** load on DFHack 53.18-r1 — use a build made for your exact DFHack version.

## Features

- **Smooth pan** — WASD / arrow keys and middle-mouse grab-drag with fractional tile motion, no visible tile-boundary judder
- **Smooth zoom** — mouse wheel glides in and out around the cursor (RimWorld-style), on a retained-frame compositor that removes the black rebake bands of vanilla zoom
- **Stable HUD** — toolbar, panels and overlays stay fixed while the map moves underneath
- **Mouse sync** — world picks, mining designation drag and placement ghosts stay aligned with the shifted view
- **smooth-movement compatible** — works together with DFHack 53.18's `smooth-movement` plugin: map fills and interpolated sprites receive the same pan shift and zoom transform as tile blits, with no black trail artefacts
- **Smart performance** — conditional z-rebake only when lower levels / cliffs are visible, lazy minimap rebuilds while panning
- **Diagnostics** — `smoothpan diag` / `smoothpan selftest` and F7–F11 capture tooling

## Install

You need two things: [DFHack](https://github.com/DFHack/dfhack/releases) for your exact DF version, and the SmoothPan plugin from the [Releases page](https://github.com/leomaresc/SmoothPan-Dwarf-Fortress/releases). No raw edits or init files are required.

### Windows

1. Download `smoothpan-v1.3.3-windows-dfhack-53.18-r1.zip` and extract it.
2. Copy `smoothpan.plug.dll` to `<Dwarf Fortress>\hack\plugins\`.
3. Launch DF through DFHack and, in the DFHack console:

   ```
   plugin load smoothpan
   enable smoothpan
   ```

   You should see `SmoothPan 3.26.x enabled`. Pan with **WASD** or middle-mouse drag.

   > [!NOTE]
   > The Windows release is a CI build and is marked untested; the Linux build is the tested path. Report problems with `smoothpan diag` output (see [docs/DIAGNOSTICS.md](docs/DIAGNOSTICS.md)).

### Linux

```bash
tar xzf smoothpan-v1.3.3-linux-dfhack-53.18-r1.tar.gz
cd smoothpan-v1.3.3-linux-dfhack-53.18-r1/
./tools/linux/install.sh   # finds DF (Steam/Flatpak/DF_DIR), checks the DFHack version, installs
```

Then run `enable smoothpan` in the DFHack console. Full guide, including version/glibc troubleshooting: [docs/LINUX_TESTING.md](docs/LINUX_TESTING.md).

### Optional — auto-load every session

Add to `dfhack-config/init/dfhack.init` (create it if missing):

```
plugin load smoothpan
enable smoothpan
```

To remove: `plugin unload smoothpan`, then delete `smoothpan.plug.dll` (or `.so`) from `hack/plugins/`.

## Controls

| Input | Action |
|---|---|
| **WASD** / arrow keys | Smooth camera pan |
| **Middle-mouse drag** on the map | Grab-pan (same camera as WASD) |
| **Mouse wheel** over the map | Smooth zoom around the cursor |
| **F7** | Perf capture (~450 frames to log) |
| **F9** | Telemetry dump |

Useful console commands: `smoothpan` (show modes), `smoothpan zoom off` / `smoothpan compositor off` (fall back to vanilla zoom / the 3.23 direct path), `smoothpan diag`, `smoothpan selftest`. Logs land in `dfhack-config/smoothpan/`.

## Building from source

Only needed for development, or if your DF/DFHack version has no pre-built release yet. Builds run in CI (`.github/workflows/release.yml`) on Linux (gcc-11) and Windows (MSVC); pushing a `v*` tag publishes the `-linux` and `-windows` releases.

**Linux:** `tools/linux/build.sh` clones DFHack at the exact tag installed in your DF folder, builds the plugin and installs it (`--install-deps` first if needed).

**Windows:** requires a full [DFHack](https://github.com/DFHack/dfhack) source tree, Visual Studio 2022 and CMake; MinHook is vendored in `third_party/minhook`. Copy or symlink `src/` into `dfhack/plugins/external/smoothpan/`, then:

```powershell
cmake --build "{DFHack build dir}" --target smoothpan --config Release
```

Or use `deploy.ps1` (edit `$DfPath` for non-default Steam installs).

## Documentation

| Document | Contents |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | How it works — hooks, coordinates, pipeline |
| [docs/SMOOTH_ZOOM.md](docs/SMOOTH_ZOOM.md) | Smooth zoom: compositor + zoom camera design |
| [docs/MOUSE_SYNC.md](docs/MOUSE_SYNC.md) | Mouse + designation compensation |
| [docs/PERFORMANCE.md](docs/PERFORMANCE.md) | Pan z-rebake policy, minimap throttling |
| [docs/DIAGNOSTICS.md](docs/DIAGNOSTICS.md) | F7/F9 tooling, `diag` / `selftest` |
| [docs/LINUX_TESTING.md](docs/LINUX_TESTING.md) | Linux install, testing and results collection |
| [docs/STATUS_3.11.md](docs/STATUS_3.11.md) | Project status and version history |

## Known limitations

- **Fortress mode only** — not adventure or legends mode
- **Version-locked** — the plugin must match your DF + DFHack version; after a game update, wait for the matching DFHack and SmoothPan builds
- **Minimap** may lag while panning in lazy mode and catches up when you stop
- **Cliff / open-air views** trigger a full z-rebake while panning (required for visual correctness)
- **Zoom transitions**: slight black bands or black squares can flicker while zooming in/out (more noticeable with DFHack's `smooth-movement` enabled); the settled view is unaffected - `smoothpan zoom off` (vanilla wheel) avoids it
- **Surface background with compositor**: on surface views the background can render black with the compositor enabled; workaround `smoothpan compositor off`
- On Linux, keys are read from SDL, so the DF window must have focus

---

*Fork of [Jospehty/SmoothPan-Dwarf-Fortress](https://github.com/Jospehty/SmoothPan-Dwarf-Fortress), maintained by [@leomaresc](https://github.com/leomaresc) with AI assistance. Built on [DFHack](https://github.com/DFHack/dfhack); uses [MinHook](https://github.com/TsudaKageyu/minhook) for SDL interception. Original SmoothPan work belongs to its upstream author — please credit Jospehty for the plugin this fork is built on.*