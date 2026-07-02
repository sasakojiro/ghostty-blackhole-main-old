# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Windows desktop black-hole screensaver built on Eric Bruneton's black-hole shader. C++17, OpenGL 3.3 + Win32/WGL, ImGui for config, Windows Graphics Capture (WGC) for desktop capture. MinGW-w64 / MSYS2 UCRT64 toolchain, CMake build. A fork of a macOS Ghostty terminal decoration, rewritten as a Win32 desktop overlay.

## Build & run

Toolchain: MSYS2 UCRT64 (`C:/msys64/ucrt64/bin`). `g++` MUST be on PATH or it silently fails (DLL load) and the old `build/blackhole.exe` keeps running — `build_blackhole.ps1` line 1 sets PATH explicitly for this reason.

- **PowerShell one-shot**: `powershell -File build_blackhole.ps1` — compiles with `-O2`, embeds icon via `windres`, copies `shaders/` + `blackhole.glsl` into `build/`.
- **VS Code**: `Ctrl+Shift+B` = `build-debug` (default, `-O0 -g`); `build-release` task also exists. `launch.json` runs the debug build with GDB.
- **CMake** (alternative): `cmake -B build -G "MinGW Makefiles"` then `cmake --build build`. CMakeLists auto-copies `libwinpthread-1.dll` to the output dir.
- **Run**: `build/blackhole.exe`. **Kill all instances**: `taskkill /f /im blackhole.exe`.

Linker flags required: `-lglfw3 -lopengl32 -lgdi32 -ld3d11 -ldxgi -lruntimeobject -ldwmapi -lcomctl32 -lole32` plus `-mwindows` for the windowed subsystem.

## Entry points & process model

`main.cpp:main()` dispatches on `argv[1]`:

| Invocation | Role |
|---|---|
| `blackhole.exe` | Show ImGui config panel, then drop into tray-icon monitor loop |
| `blackhole.exe --render` | Renderer subprocess — fullscreen black-hole window. Spawned/killed by monitor |
| `blackhole.exe --config` | Show config panel only, save, exit (launched from tray right-click "配置") |
| `blackhole.exe --monitor` | Skip config panel, load `blackhole_presets.txt`, go straight to tray monitor |

The dual-process split (monitor vs `--render`) is deliberate: Win11 DWM applies a yellow accent border to fullscreen transparent windows, and show/hide triggers DWM cache rebuild. Opacity-hide / ShowWindow / 1×1-pixel / WM-hook attempts all failed (see README table). The stable solution is to **terminate the renderer process when active and spawn a fresh one when idle** — each spawn gets a clean GL context + DWM state + a unique window title `BH_<PID>` to defeat DWM cache matching.

On launch, the working directory is auto-set to the project root (parent of `build/`) in `main.cpp:638-645`. All shader and preset paths are relative to this root.

## Architecture

### Rendering pipeline (OpenGL, default path)

`blackhole.glsl` is the **unmodified** upstream shader — never edit it directly. The desktop host assembles the final fragment shader at runtime in `buildFragmentShader()` (`main.cpp:198`):

1. Concatenate `shaders/frag_desktop_header.glsl` (uniform declarations) + `blackhole.glsl` body.
2. String-replace `const float X = V;` → `float X = uX > 0.0 ? uX : V;` for the 7 GUI-tunable constants (`HOLE_RADIUS`, `DISK_GAIN`, `DISK_TEMP`, `EXPOSURE`, `DRIFT_SPEED`, `STAR_GAIN`, `DISK_INCL`). Negative uniform = use shader default.
3. Replace `demoLook()` with a uniform-array-driven version reading `uPresetTemp[16]` etc., supporting 3 play modes (sequential / loop / random).
4. Replace `#define SIZE_MODE MODE_TOKENS` → `MODE_DEMO`; strip `mod(iTime, DEMO_SEC)` time wrapping so the hole grows monotonically; set `WORK_AREA = 0.0;` and `shield = vis;` so distortion covers the full screen.
5. Inject `uRandPhase` into `lissa()`/`cos()`/`sin()` calls for trajectory randomization.

GLSL functions are loaded manually via `Win32GL_GetProcAddress` (`main.cpp:55-127`) — there is no GLAD/GL3W dependency.

### Desktop capture

WGC is the default (`capture_wgc.cpp`): D3D11 device → WinRT `GraphicsCaptureItem` / `FramePool` → `CopyResource` to staging texture → `Map` for CPU readback → `glTexSubImage2D`. This CPU round-trip is intentional: it isolates GPU-async races that made the D3D11-direct path infeasible (see `WGC_vs_DXGI.md`).

DXGI Duplication (`capture_dxgi.cpp`) is fully implemented but **not used** — `ReleaseFrame`/`AcquireNextFrame` pairing is too strict (one missed frame invalidates the entire stream).

Before showing the window, the renderer warms up WGC by pulling ~5 stable frames whose dimensions match the GL texture (`main.cpp:920-950`); without this the first visible frame is garbage.

### Window / DWM layering

`win32_gl.cpp` creates the renderer window (NOT GLFW — GLFW lacks control over the desktop-overlay ex-styles). The ex-style combination is load-bearing:

```
WS_EX_NOACTIVATE | WS_EX_TOPMOST | WS_EX_TOOLWINDOW | WS_EX_TRANSPARENT | WS_EX_LAYERED
```

`WS_EX_TOPMOST` as an **ex-style at creation** is the DWM-stable form (not `SetWindowPos(HWND_TOPMOST)` at runtime, which drifts). `WM_NCHITTEST → HTTRANSPARENT` enables mouse-through. Plus DWM defenses: `DWMWA_BORDER_COLOR=0`, `DWMNCRP_DISABLED`, `WS_EX_NOREDIRECTIONBITMAP`, `DwmEnableBlurBehindWindow(FALSE)`, `DwmFlush()`, `WM_NCCALCSIZE → 0`, and `WDA_EXCLUDEFROMCAPTURE` to prevent self-capture feedback.

GLFW is still used for the **config panel** only (`gui_config.cpp`).

### Idle / video detection

`isWatchingVideo()` (`main.cpp:416`) runs every 1 s from the monitor's `WM_TIMER`. Three layers:

1. `SHQueryUserNotificationState` → `QUNS_RUNNING_D3D_FULL_SCREEN` / `QUNS_PRESENTATION_MODE`.
2. Foreground window rect ≥ screen size (excluding `WS_MAXIMIZE`普通 windows — only true borderless-fullscreen games count).
3. Process-name match (CN + EN, lowercased UTF-8) against browser / video-platform / local-player / game-launcher lists, plus audio-session peak check via `IAudioMeterInformation`.

**Critical**: the renderer's own fullscreen window would match layer 2 and trigger a kill→respawn→kill death loop. It is excluded by checking the `WS_EX_NOACTIVATE | WS_EX_TOPMOST | WS_EX_TRANSPARENT` combo AND class name `BlackHoleWGL` (`main.cpp:421-430`). Any new fullscreen-overlay + video-detection code must preserve this self-exclusion.

Wallpaper Engine audio is filtered out by process-name — only **foreground** video apps count as active.

### Config persistence

`blackhole_presets.txt` — text format `v4` (header line `# Blackhole Presets v4`). Line 2 is `mode idleSec slotSec playMode videoAsIdle autoStart`. Then `16` (preset count) followed by 14-float preset rows. **v3 files are ignored** and overwritten with defaults — bumping the version is a deliberate reset.

## Key gotchas

- **GLSL `const` vs uniform**: `const float X = uHomeX;` will not compile — `const` requires a compile-time initializer. The runtime replacer drops `const` for these specific constants. Same trap when adding new uniform-overridable constants.
- **String-replace precision**: replacements are anchored on exact substrings (e.g. `const float WORK_AREA` → `const float WORK_AREA = 0.0;` — note the semicolon). Off-by-one in the replace range leaves duplicate text or missing semicolons → GLSL syntax errors that surface only in `blackhole_debug.txt`.
- **`-lole32`** is required for `CoInitializeEx`/`CoCreateInstance` — easy to drop when trimming the link line.
- **Cursor hiding**: WGC `IsCursorCaptureEnabled=false` is preferred over `SetSystemCursor(OCR_NORMAL, empty)`. The global-replace approach leaves the cursor permanently hidden if the process crashes or loses focus. `Win32GL_Shutdown` calls `SystemParametersInfo(SPI_SETCURSORS)` as a belt-and-suspenders reset.
- **D3D11 path is dead code**: `d3d11_renderer.cpp`, `win32_window.cpp`, `shaders/blackhole.hlsl`, `fullscreen_vs.hlsl`, `renderer_interface.h`, `texture_source.h` are a complete alternative stack. Enable via `#define BLACKHOLE_USE_D3D11` (or uncomment line 34 of `CMakeLists.txt`). It fails in practice due to WGC frame-pool race conditions — see README "D3D11 渲染路径实验". Do not assume it works if re-enabled.
- **`tuner/`** (Swift) is the upstream macOS GUI and is not built/used on the Windows path — leave it alone unless working the macOS fork.
- **Debug log**: renderer writes `blackhole_debug.txt` on every launch (overwritten). Shader compile/link errors, WGC warmup frame counts, and uniform random-seed values land here when something renders wrong.

## Files worth knowing

- `blackhole.glsl` — source-of-truth shader; do not edit (runtime-patched).
- `shaders/frag_desktop_header.glsl` — uniform declarations for the desktop host; the list of `uPreset*` arrays here must stay in sync with `buildFragmentShader()` and the `gl_Uniform1fv` calls in `main.cpp`.
- `src/main.cpp` — entry, dispatch, shader assembly, monitor, `isWatchingVideo`, renderer loop. ~1000 lines, the central file.
- `src/win32_gl.cpp` — native window + WGL; the ex-style / DWM defense lives here.
- `src/capture_wgc.cpp` / `capture_dxgi.cpp` — capture backends.
- `resource.rc` + `blackhole.ico` — icon resource (icon ID = 100); `windres --output-format=coff` compiles it.
- `CHANGES.md` — detailed change log vs upstream with the why-behind-each-fix; read this before debugging subtle Win32/DWM behavior.
