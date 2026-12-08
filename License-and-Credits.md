KytyPlus is distributed under the [GNU General Public License version 2](https://github.com/Coder787-source/KytyPlus/blob/main/LICENSE). Third-party components retain their own licenses. When distributing binaries, provide the corresponding source as required by the GPL and honor the licenses of bundled components.

## Project lineage and contributions

- [KytyPS5](https://github.com/KytyPS5/KytyPS5): primary upstream foundation.
- [Kyty](https://github.com/InoriRus/Kyty): original project and upstream ancestor. Its MIT license is preserved in the source tree.
- [BryKytyPS5](https://github.com/BryanKAdams/BryKytyPS5): integrated Astro-related compatibility work, including shader, wave, mesh and synchronization fixes; see the [integration commit](https://github.com/Coder787-source/KytyPlus/commit/8a5f041ef1de52c12c939fa483fe43c9813c4f5e).
- [SamuelH98](https://github.com/SamuelH98): NAPS decoding improvements, [PR #22](https://github.com/Coder787-source/KytyPlus/pull/22).
- [shadPS4](https://github.com/shadps4-emu/shadPS4): separate PS4 backend and technical reference; not a merged PS5 fork.

See the [repository credits](https://github.com/Coder787-source/KytyPlus#license-and-credits), commit history and third-party license files for the full and evolving attribution. Research references are not necessarily incorporated code.

## Testers and compatibility reports

Thanks to the people who tested games and builds, shared diagnostic logs or footage, and reproduced issues across releases.

| Tester | Contribution | Report |
| --- | --- | --- |
| [@2mg](https://github.com/2mg) | Tested *Demon’s Souls* across releases and shared launch failures, missing-log diagnostics, and tutorial performance. | [Issue #16](https://github.com/Coder787-source/KytyPlus/issues/16), [follow-up #17](https://github.com/Coder787-source/KytyPlus/issues/17#issuecomment-6497204519) |
| [@Coder787-source](https://github.com/Coder787-source) | Maintainer testing on Radeon 840M, including the *Silent Hill 2 Remake* warning screen and early *Astro Bot* gameplay. | [Compatibility list](https://github.com/Coder787-source/KytyPlus/blob/main/COMPATIBILITY.md), [iGPU test notes](https://github.com/Coder787-source/KytyPlus#igpu-status) |
| [@CorpseSlayer](https://github.com/CorpseSlayer) | Recorded early *Dead Cells* menu footage and tested external-drive launching and the command-line workaround. | [Issue #3](https://github.com/Coder787-source/KytyPlus/issues/3#issuecomment-5142512788) |
| [@d1983daniel-collab](https://github.com/d1983daniel-collab) | Tested *Astro Bot* on Apple M4 Pro with Rosetta 2 and MoltenVK, documenting rendering milestones, shader issues, frame rate, and repeatable artifacts. | [Issue #27](https://github.com/Coder787-source/KytyPlus/issues/27), [issue #30](https://github.com/Coder787-source/KytyPlus/issues/30) |
| [@DioBrandolo](https://github.com/DioBrandolo) | Reported a crash after the 2D logos when *Astro Bot* began loading 3D graphics. | [Issue #23](https://github.com/Coder787-source/KytyPlus/issues/23) |
| [@djsmiley007](https://github.com/djsmiley007) | Retested *LEGO Voyagers* on Apple M1 and supplied MoltenVK logs and observations of a black screen with audio. | [Issue #18](https://github.com/Coder787-source/KytyPlus/issues/18) |
| [@gh0sti](https://github.com/gh0sti) | Reported that the macOS launcher could not find the emulator and confirmed that newer builds resolved it. | [Issue #21](https://github.com/Coder787-source/KytyPlus/issues/21) |
| [@M4fk33s](https://github.com/M4fk33s) | Reported *Astro Bot* crashing after the intro on Linux with KytyPlus v5.9. | [Issue #26](https://github.com/Coder787-source/KytyPlus/issues/26) |
| [@Naimbd69](https://github.com/Naimbd69) | Compared releases on Intel Arc A580 and supplied *Dead Cells* launch diagnostics and a *New Joe & Mac: Caveman Ninja* path-loading log. | [Discussion #15](https://github.com/Coder787-source/KytyPlus/discussions/15#discussion-11002991), [follow-up](https://github.com/Coder787-source/KytyPlus/discussions/15#discussioncomment-18895681) |
| [@pknetworksolutions](https://github.com/pknetworksolutions) | Reported and retested *Gran Turismo 7* package extraction failures, sharing NAPS logs across builds. | [Issue #20](https://github.com/Coder787-source/KytyPlus/issues/20) |
| [@SamuelH98](https://github.com/SamuelH98) | Reproduced the *Gran Turismo 7* package decode failure and tested the NAPS decoder correction. | [Issue #20 test](https://github.com/Coder787-source/KytyPlus/issues/20#issuecomment-6757509493), [PR #22](https://github.com/Coder787-source/KytyPlus/pull/22) |
| [@Shooter-24](https://github.com/Shooter-24) | Tested *Astro’s Playroom* launching and reported problems loading a patch and locating the game log. | [Issue #13](https://github.com/Coder787-source/KytyPlus/issues/13) |
| [@Tanaka-zi](https://github.com/Tanaka-zi) | Retested *Demon’s Souls* on Linux across builds and documented crashes in the intro and character creator. | [Issue #17](https://github.com/Coder787-source/KytyPlus/issues/17) |
| [@testa9401-jpg](https://github.com/testa9401-jpg) | Shared a comparative KytyPS5 run that reached the menu before a Vulkan device-loss crash on a Radeon RX 6700 XT. | [Discussion #15 comment](https://github.com/Coder787-source/KytyPlus/discussions/15#discussioncomment-20053175) |
| [@XBIT-ST](https://github.com/XBIT-ST) | Tested the launcher and reported invisible menu buttons that still responded to clicks. | [Issue #11](https://github.com/Coder787-source/KytyPlus/issues/11) |
| [@ztaxEvador](https://github.com/ztaxEvador) | Reported *Sonic Superstars* gameplay, stutter, and level-transition crashes on Windows and supplied a follow-up crash log. | [Issue #12](https://github.com/Coder787-source/KytyPlus/issues/12) |

The v3.9 entries for *Klonoa Phantasy Reverie Series* and *Smurfs Kart* refer to recordings that are now unavailable. Tester names for those recordings could not be verified. [Compatibility list](https://github.com/Coder787-source/KytyPlus/blob/main/COMPATIBILITY.md)

## Legal use and affiliation

KytyPlus is independent and is not affiliated with or endorsed by Sony Interactive Entertainment. PlayStation and related marks belong to their owners. The project does not include games or Sony firmware and does not support piracy. Only use files you have lawfully obtained. See the [legal disclaimer](https://github.com/Coder787-source/KytyPlus/blob/main/DISCLAIMER.md).

Software is provided as-is, without warranty. Back up data and review releases before running them.
