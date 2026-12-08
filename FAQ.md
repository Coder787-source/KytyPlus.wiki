**Is KytyPlus a finished PS5 emulator?** No. It is experimental, with incomplete game and graphics support.

**Can I play every PS5 game?** No. Check [Compatibility](https://github.com/Coder787-source/KytyPlus/wiki/Compatibility) for specific reported builds. Menus and early in-game rendering are not playability guarantees.

**Can I play PS4 games?** Some PS4 titles may be launched using the bundled shadPS4 backend. That is separate from native PS5 emulation; see [Games and Packages](https://github.com/Coder787-source/KytyPlus/wiki/Games-and-Packages).

**Do I need PS5 firmware?** Not for the intended PS5 HLE path. Do not download or request proprietary firmware from the project. A delegated PS4 backend may have its own legally dumped module requirements.

**Why does my game not boot even though it is listed as playable?** Differences in game update, title ID, emulator build, host hardware, driver or settings can change the result. Historical reports are not guarantees.

**Can an iGPU run KytyPlus?** The project has documented early rendering on AMD Radeon 840M, including a Silent Hill 2 content-warning screen. This does not mean iGPUs can run demanding titles at playable FPS. Shared memory and bandwidth are important limitations.

**Does Apple Silicon run the native ARM version?** Use the official x86-64 macOS build through Rosetta 2 on Apple Silicon. MoltenVK translates Vulkan graphics calls to Metal. See [macOS and MoltenVK](https://github.com/Coder787-source/KytyPlus/wiki/macOS-and-MoltenVK).

**Is FSR 3.1 guaranteed to work in any game?** No. Real temporal inputs and a suitable provider are required. The fallback may be active. See [Configuration and Performance](https://github.com/Coder787-source/KytyPlus/wiki/Configuration-and-Performance).

**Does PS5 Pro mode include PSSR?** No. Experimental Pro-mode reporting/AGC compatibility is not native PSSR.

**Why do I need the entire archive?** The emulator and launcher use accompanying runtime libraries and data. A lone executable is not a complete installation.

**How do I help?** Test legal games, share reproducible logs and exact versions, or submit focused changes. See [Reporting Bugs](https://github.com/Coder787-source/KytyPlus/wiki/Reporting-Bugs) and [Developer Guide](https://github.com/Coder787-source/KytyPlus/wiki/Developer-Guide).
