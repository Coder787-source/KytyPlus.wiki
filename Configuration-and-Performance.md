Start with the defaults of the exact build you downloaded. Change one option at a time, repeat the same scene and save the log. Settings vary across versions; use the launcher and `kyty_emulator --help` as the authoritative description of the options your build exposes.

## Graphics settings

| Setting / subsystem | Meaning and limitations |
|---|---|
| Present mode | VSync, Mailbox or Immediate where the Vulkan surface supports them. Unsupported choices can fall back. Changing presentation does not fix slow guest rendering. |
| Shader/pipeline cache | Vulkan pipeline data persists under `_PipelineCache/<TitleID>.bin`. Compatible caches may reduce repeat compilation; they do not guarantee higher steady-state FPS. |
| Integrated GPU mode | Applies iGPU-oriented defaults and shared-memory-related choices. Game-level performance improvements are not guaranteed. |
| Texture LOD bias | Can affect texture sharpness and bandwidth. Benchmark with identical resolution and scene. |
| Resolution / scaling | Changes host presentation or supported scaling behavior. Do not infer that guest render resolution changed just because the window is smaller. |
| PS5 Pro mode | Experimental console-mode reporting and AGC compatibility. Not native PSSR or a promise of Pro-enhanced graphics. |
| FSR 3.1 | Experimental temporal integration, with a fallback where required inputs or provider support are unavailable. |

## FSR 3.1 temporal upscaling

Windows x64 builds include AMD's signed Vulkan provider by default. Temporal upscaling requires genuine scene color, depth, motion vectors and camera metadata. Without a verified input producer or title profile, the fallback is expected. Linux and macOS normally use the spatial/blit fallback unless compatible provider support is explicitly configured. Use **F10** on supported builds to check whether the temporal provider or fallback is active. The integration handles upscaling only.

For input validation and profile development, see [FSR 3.1 integration and title-profile discovery](https://github.com/Coder787-source/KytyPlus/blob/main/docs/FSR31.md). Do not invent resource identities, camera values or velocity data to claim temporal support.

## Controls

KytyPlus includes SDL controller mapping. Connect your controller before launching, select it in the launcher settings if exposed, and test input independently of rendering. A recognized controller does not prove that the game's input or HLE path is implemented.

## Compare performance between builds

- Use the same exact build, title version, scene, resolution and settings for both runs.
- Distinguish a cold cache from a warm cache. Include the GPU model, driver, RAM and OS.
- Record an FPS range over a repeatable section and mention visible stutter. A momentary peak can hide uneven frame delivery.
- Use normal logging for diagnosis; do not compare diagnostic-heavy captures against silent runs as if they were equivalent.
- On a unified memory architecture (UMA), the CPU and integrated GPU share system RAM. Record total memory use and any paging when comparing runs.

See [macOS and MoltenVK](https://github.com/Coder787-source/KytyPlus/wiki/macOS-and-MoltenVK) for Apple-specific behavior and [Troubleshooting](https://github.com/Coder787-source/KytyPlus/wiki/Troubleshooting) for cache isolation.
