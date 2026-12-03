<p align="center">
  <img src="https://raw.githubusercontent.com/RealEragosBilal/ViceCore/main/docs/vicecore-banner.png" alt="ViceCore" width="100%">
</p>

<h1 align="center">ViceCore</h1>

<p align="center">
  <strong>An experimental Xbox Series X|S compatibility layer for Windows PC.</strong><br>
  Native game code. Translated console graphics. PC-side enhancements.
</p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-pre--release-orange">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-blue">
  <img alt="Graphics API" src="https://img.shields.io/badge/graphics-DirectX%2012-0078D4">
  <img alt="Release" src="https://img.shields.io/badge/first%20public%20release-coming%20soon-yellow">
</p>

> **The first public build is planned for release within the next few days.** The build is still being validated. The exact release date will be announced once the final checks are complete. There is no public download yet.

---

## What is ViceCore?

ViceCore is an experimental emulator and compatibility layer for Xbox Series X|S games on Windows PCs. It runs the game's own executable code natively on the PC while translating and emulating the console-specific system and graphics interfaces that the game expects.

The goal is to make a supported console game run on Windows while taking advantage of PC hardware and optional technologies such as NVIDIA DLSS and frame generation.

ViceCore is in **early development**. Compatibility is currently limited: one game is the primary supported target, and other titles are not guaranteed to work.

ViceCore is not affiliated with or endorsed by Microsoft, Rockstar Games, NVIDIA, AMD, or any other game developer or hardware vendor.

## Current build at a glance

| Component | Current state |
| --- | --- |
| Platform | Windows 10 / Windows 11 |
| Graphics API | Direct3D 12 |
| Architecture | Native execution with console system and graphics translation |
| Build type | Optimized Rust release build |
| Rust edition | 2024 |
| Upscaling | Game's native path and NVIDIA DLSS options |
| Frame generation | NVIDIA DLSS Frame Generation; AMD FSR 3 option |
| In-game settings | Redesigned F1 control menu |
| Performance overlay | Startup notices for DLSS / frame generation and performance-related status |
| Public release | Planned within the next few days; final validation in progress |

The current executable is built as `vicecore.exe`. The public release package and installation instructions will be published when the first release is ready.

## Graphics and performance features

### NVIDIA DLSS

ViceCore can use NVIDIA DLSS for supported upscaling modes. The F1 menu exposes the available DLSS options, including:

- Off
- DLAA
- Quality
- Balanced
- Performance
- Ultra Performance

The exact modes available depend on the selected rendering profile and the game's resolution path. DLSS components are NVIDIA's own files and are not bundled as ViceCore code. The launcher can guide users through obtaining the required components from NVIDIA's official distribution source.

### Frame generation

ViceCore supports multiple frame-generation paths, depending on the GPU:

| GPU | Frame-generation option | Notes |
| --- | --- | --- |
| GeForce RTX 40 / RTX 50 | NVIDIA DLSS Frame Generation | DLSS FG support depends on the GPU generation; RTX 40 supports 2x, while higher multi-frame generation factors require RTX 50 |
| GeForce RTX 20 / RTX 30 | AMD FSR 3 Frame Generation | DLSS upscaling can still be used; FSR 3 frame generation is limited to 2x |
| GeForce RTX 20 / RTX 30 with optional third-party mod | DLSS Multi Frame Generation via MFG Unlocker | Experimental third-party modification, not developed or supported by NVIDIA or ViceCore |
| Other GPUs | No supported frame-generation path at present | The game may still run without frame generation if the hardware and driver support the required graphics features |

The F1 menu provides controls for the frame-generation type and whether frame generation is enabled. The game also displays a startup notice explaining which path is active, or why it is unavailable.

Frame generation creates additional displayed frames. It does **not** make the game's simulation or input processing run at the generated frame rate, so generated FPS should not be confused with the base rendering FPS.

### F1 in-game control menu

The in-game F1 menu is being redesigned as a more readable control center. The current UI work includes:

- A wider, more structured layout.
- Clearer section headings and setting labels.
- More prominent selected options and aligned value fields.
- Improved typography and spacing.
- Easier access to graphics, DLSS, frame-generation and other runtime settings.

The redesign is intended to improve readability without removing the existing settings or changing their underlying behavior.

### Startup status display

At game startup, ViceCore displays a temporary status notice near the top-center of the screen. It explains the active DLSS and frame-generation configuration, including cases where a feature cannot be enabled or required components are missing. The same information is also written to the console/log output.

## Performance: current benchmark notes

Performance varies significantly with the scene, resolution, GPU, driver, shader-cache state and selected settings. The numbers below are **individual development measurements**, not guaranteed results or a universal benchmark.

### Measured results

| Test / hardware | Configuration comparison | Recorded result |
| --- | --- | --- |
| RTX 5070, native 1440p city route (Dec 2, 2026) | DLAA baseline vs. graphics-heap / constant-buffer optimizations | **16.3 FPS vs. 14.1 FPS**, approximately **15% higher** |
| RTX 5070, native 1440p city flights (Dec 2, 2026) | Page-buffer optimization enabled vs. disabled | **15.8–16.3 FPS vs. 15.7–16.0 FPS**; shared GPU memory use was also lower by roughly 1.9–2.3 GB |
| RTX 5070, native 1440p city route (Nov 30, 2026) | Combined card-side optimization set vs. previous configuration | **17.4–18.4 FPS vs. 15.7 FPS**; recorded dips were approximately **12.7–15.7 FPS vs. 8.8–10 FPS** |
| RTX 3090, native 1440p recorded frame | Sampled-texture tracking disabled vs. enabled | GPU frame time **52.1 ms vs. 62.8 ms**; the same image was produced in this test |
| RTX 4070 Ti SUPER | Background card-compute option enabled vs. disabled | **17.4 FPS vs. 19.0 FPS**; the option was therefore left disabled by default |

These results come from specific development runs and should be read as comparisons between configurations on the same test setup. They do not predict the FPS another PC will achieve.

### Important benchmark limitations

- The figures above were recorded on the GPUs listed in the table, not on every supported GPU.
- There is currently **no verified, standardized benchmark result for an RTX 4070 SUPER** in the public performance table.
- City routes, cutscenes, menus and first-time shader compilation have very different workloads.
- The first launch of a new build can be much slower while shaders are compiled and cached. Later launches should avoid repeating that full first-run warm-up for the same build.
- DLSS Frame Generation can increase displayed FPS, but it does not remove the cost of rendering the base frames.

More repeatable benchmark results will be added as testing continues.

## System requirements

The current development configuration targets:

- Windows 10 or Windows 11.
- A recent NVIDIA GeForce RTX graphics card.
- At least 32 GB of system RAM.
- An SSD.
- A recent, compatible graphics driver.
- A legally obtained game dump supplied by the user.

Some features have additional GPU-generation requirements. Windows 10 may also require the newer Direct3D 12 Agility runtime for Shader Model 6.6 support. The release guide will explain the required setup and how ViceCore handles missing components.

## First public release

**Target: within the next few days.**

Before publishing the first build, the remaining work focuses on final validation, including:

- Release-build verification.
- Checking the redesigned F1 menu in-game.
- Checking the startup DLSS / frame-generation notices.
- Verifying the documented setup and required runtime files.
- Reviewing stability and known limitations.

The date is a target, not a promise. If testing finds a release-blocking issue, the release may be delayed rather than shipping a build that is not ready.

When the build is released, this repository will be updated with the download link, version information, installation guide and known issues.

## Legal and ownership

ViceCore does not include game executables, game data, firmware, proprietary SDK files or third-party DLSS / FSR binaries. Users must provide their own legally obtained game dump. Third-party components remain the property of their respective owners and are obtained separately from their official sources where applicable.

ViceCore is an independent community project. It is not affiliated with, sponsored by, or endorsed by Microsoft, NVIDIA, AMD, Rockstar Games, or any other rights holder.

## Project status

| Area | Status |
| --- | --- |
| Core emulator / compatibility work | Active development |
| Direct3D 12 graphics path | Active development |
| DLSS integration | Implemented; ongoing validation |
| Frame-generation integration | Implemented for supported paths; ongoing validation |
| F1 menu redesign | Implemented in the current development build; in-game validation ongoing |
| Startup status messages | Implemented |
| Performance optimization | Ongoing; benchmark results are scene- and hardware-dependent |
| First public release | Planned within the next few days |

---

<p align="center">
  <strong>ViceCore</strong><br>
  <sub>Early development • Windows • Direct3D 12</sub>
</p>
