KytyPlus ships an x86-64 macOS build. On Apple Silicon, Rosetta 2 runs the emulator’s CPU code and MoltenVK translates its Vulkan graphics calls to Metal. A failure in one layer can look like a freeze in the launcher, so record the first relevant error in the log.

## Bundled drivers

The main macOS release bundles a mesh-capable MoltenVK development driver as `libMoltenVK.dylib`, plus a released v1.4.2 fallback as `libMoltenVK-1.4.2.dylib`. The development driver incorporates mesh-shader compatibility work. The documented 32 KiB mesh budget reserves 8,200 bytes for staging, 16,384 bytes for local data share (LDS) and 8,184 bytes for mesh output. The limits matter because guest shaders can request more workgroup memory and mesh output than the host permits. See [Astro compatibility notes](https://github.com/Coder787-source/KytyPlus/blob/main/docs/ASTRO_COMPATIBILITY.md) and [bundling script](https://github.com/Coder787-source/KytyPlus/blob/main/scripts/bundle_moltenvk_macos.sh).

For a controlled fallback comparison, from the folder containing the executable and both libraries:

```bash
export SDL_VULKAN_LIBRARY="$PWD/libMoltenVK-1.4.2.dylib"
export QT_VULKAN_LIB="$SDL_VULKAN_LIBRARY"
./kyty_emulator --game "$HOME/Games/MyGame"
```

Start a fresh shell or unset those variables to restore normal driver selection. The older fallback can lack features required by the game; it is diagnostic, not a universal fix. Do not replace system Vulkan libraries.

## Apple GPU subgroup limitations

Apple GPUs commonly execute 32-wide SIMD groups. PS5 shaders may use Wave32 or Wave64 semantics. A graphics-stage reduction can sometimes be rewritten into a native subgroup operation if the compiler proves the pattern. But the missing half of a rasterized fragment wave does not contain another set of real fragment inputs, and ordinary fragment shaders cannot synchronize a compute-style workgroup. General 64-lane fragment execution is not established by the existing lowering.

KytyPlus includes experimental subgroup lowering and sparse-lane fixes. Their impact must be validated on Apple hardware. A successful shader compile does not prove visual equivalence.

## Astro Bot: documented reports

On an Apple M4 Pro, [@d1983daniel-collab](https://github.com/d1983daniel-collab) reported full 3D rendering in v6.5 with a locally patched MoltenVK driver, about 8–12 FPS in the intro/title sequence, and dark, stepped shading at hull/moon edges. The [v6.6 retest](https://github.com/Coder787-source/KytyPlus/issues/30#issuecomment-7530389115) reported the same FPS and shading, plus rectangular orange/green artifacts. The log also reported `Bc6HUfloatBlock` images being created as sampled-only because the device lacks storage access for that format. The report leaves the cause of the blocks open.

The maintainer requested a v6.7 retest. The linked thread records the v6.6 observations and the outstanding validation for PPSA21564. Follow [issue #30](https://github.com/Coder787-source/KytyPlus/issues/30) for later validation. See [Compatibility](https://github.com/Coder787-source/KytyPlus/wiki/Compatibility) for status terminology.

## Useful report details

Include Mac model/chip, RAM, macOS version, Rosetta status, emulator build, MoltenVK version and whether the driver is bundled or locally patched. Include the exact scene and screenshots if allowed, as well as the complete relevant log. Report frame rate and shading separately.
