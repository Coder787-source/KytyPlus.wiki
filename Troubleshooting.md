Before changing settings, record the build, back up saves, retain the full log and search [existing issues](https://github.com/Coder787-source/KytyPlus/issues). Test a clean extraction of the official archive if you suspect a missing dependency.

| Symptom | What to check |
|---|---|
| Launcher does not start | Correct OS/architecture; complete extraction; bundled Qt libraries/plugins; platform driver installation |
| Launcher cannot find emulator | Keep all installation files together; on macOS use the complete app/archive rather than moving only one executable |
| Game not listed | Correct parent folder; `eboot.bin` present; readable paths; original directory layout |
| Invalid ELF / OSABI | Valid supported executable and game format; wrong OSABI is not fixed by renaming a file |
| Missing or unimplemented HLE export | Report the exact error and module with a full log; do not acquire random firmware files as a workaround |
| Black screen / freeze | Record last rendered frame, last log entry, whether audio/input work and whether GPU device loss was logged |
| Shader compilation error | Include shader hash, exact error, backend, GPU, driver and build |
| Texture corruption | Include screenshots, scene and frame; capture format/storage-image or synchronization diagnostics if present |
| Low FPS | Compare identical scenes, distinguish shader compilation from steady state, report memory pressure and host GPU/CPU |
| Controller issue | Check OS recognition and SDL mapping; report title and controller model |

## Work through a black screen or freeze

1. Reproduce once with the default settings and preserve the full log. Note whether the failure is before the splash screen, at a menu or after gameplay starts.
2. Check whether audio continues, input responds or the frame counter advances. Record each observation, since a game can still execute while its graphics are failing.
3. If the log mentions an ELF or missing file, check the original game layout first. If it mentions shader compilation, Vulkan device loss or a missing HLE export, preserve the first error and the final log entries.
4. Compare against a known working build using the same game update, hardware and scene. See [Reporting Bugs](https://github.com/Coder787-source/KytyPlus/wiki/Reporting-Bugs) to report the first affected build.

## Isolate a stale cache

Close the emulator before changing any cache. Find the `_PipelineCache` directory used by your installation, back it up, and rename the matching title's `.bin` cache rather than deleting unrelated files. Start the game again and compare. This can increase first-run compilation time. Keep save data and configuration intact. Restore the original cache only if it is appropriate for the same build/driver.

## macOS-specific issues

See [macOS and MoltenVK](https://github.com/Coder787-source/KytyPlus/wiki/macOS-and-MoltenVK). Record the exact bundled or local MoltenVK version. Do not treat switching drivers, skipping shaders or forcing a different wave mode as proof of a fix; report the change and its effects.

## If the crash persists

Use the launcher's Share Log function if available. Otherwise save the complete relevant log, including the final error and stack trace, after reviewing it for private paths or secrets. Do not attach game binaries, firmware, keys or copyrighted shader dumps. See [Reporting Bugs](https://github.com/Coder787-source/KytyPlus/wiki/Reporting-Bugs).
