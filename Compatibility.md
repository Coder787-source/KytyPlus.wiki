A compatibility result applies to a specific emulator build, game update and host configuration. Search by **title ID** first. If reports disagree, compare the game update, OS, GPU, driver and backend before drawing a conclusion. The [repository compatibility list](https://github.com/Coder787-source/KytyPlus/blob/main/COMPATIBILITY.md) contains the full title results and report links.

## Status definitions

| Status | Meaning |
|---|---|
| Does not boot | No video output before a crash/hang |
| Boots / logos only | Splash or logo screens render |
| Reaches menu | Title screen or main menu is reachable |
| Ingame (broken) | Gameplay begins but rendering, stability or progress is broken |
| Ingame (playable-ish) | Gameplay roughly functions, with no quality guarantee |
| Playable | Report indicates gameplay holds up well enough to play; not a guarantee on other systems |
| Other | Consult the report notes |

## Selected historical PS5 reports

| Title | Recorded result | Build / source |
|---|---|---|
| Dead Cells | Playable in compatibility table | v4.1, [#3](https://github.com/Coder787-source/KytyPlus/issues/3) |
| Minecraft | Playable in compatibility table | v4.0, maintainer report |
| Klonoa Phantasy Reverie Series | Playable in compatibility table | v3.9, [recording](https://www.youtube.com/watch?v=WBa1htjsqc8&t=2s) |
| Sonic Superstars | Playable in source-build report | [#12](https://github.com/Coder787-source/KytyPlus/issues/12) |
| Silent Hill 2 Remake | Interactive content-warning screen, single-digit FPS | v3.5, Radeon 840M maintainer report |
| Astro Bot | Mixed reports: broken gameplay on one iGPU build, boot failure on another, 3D scene with artifacts on M4 Pro | [compatibility list](https://github.com/Coder787-source/KytyPlus/blob/main/COMPATIBILITY.md), [#26](https://github.com/Coder787-source/KytyPlus/issues/26), [#30](https://github.com/Coder787-source/KytyPlus/issues/30) |

For example, Astro Bot PPSA21567 reached gameplay with severe limitations on a Radeon 840M in v4.5, while another report for PPSA21567 recorded a boot failure in v5.9. The Apple M4 Pro report covers PPSA21564 and a locally patched graphics driver. Follow the linked reports for the exact conditions.

## Native PS5 vs PS4

Native PS5 titles execute in KytyPlus. PS4 titles may use shadPS4 delegation. The [upstream shadPS4 compatibility tracker](https://github.com/shadps4-compatibility/shadps4-game-compatibility) describes that backend; its counts must not be added to native PS5 counts.

## Submit a new result

Use the [Compatibility Report form](https://github.com/Coder787-source/KytyPlus/issues/new?template=compatibility.yml). Include exact build, hardware, driver, game version, title ID, settings, furthest point reached, log and performance information. Maintainer-approved reports are incorporated into the repository's compatibility list through its issue workflow.
