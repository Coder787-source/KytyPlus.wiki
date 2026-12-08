KytyPlus expects legally obtained game directories or compatible packages. The PS5 HLE path does not require a bundled Sony firmware image. No games, firmware or copyrighted system modules are supplied by this project.

## Game directory

A typical PS5 game dump includes its executable and required accompanying files:

```text
MyGame/
  eboot.bin
  sce_sys/
  (other game-specific data and directories)
```

`eboot.bin` is the game executable. `sce_sys` and the remaining files belong to the same game directory. Keep the original names and layout so the executable can find its data.

## Launcher

1. Open the launcher’s global settings.
2. Add the parent folder that holds your game directories. For example, add `D:\Games` if the executable is at `D:\Games\MyGame\eboot.bin`. The launcher searches subfolders for `eboot.bin`.
3. Select the game in the launcher and start it. If the launcher finds the game but it fails to boot, save the log and check [Troubleshooting](https://github.com/Coder787-source/KytyPlus/wiki/Troubleshooting). The scan only confirms that it found an executable.

## Command line

Windows PowerShell (from the installed emulator directory):

```powershell
.\kyty_emulator.exe --game 'D:\Games\MyGame'
.\kyty_emulator.exe --game 'D:\Games\MyGame\eboot.bin'
.\kyty_emulator.exe --help
```

On Linux or macOS, open a shell in the directory containing `kyty_emulator`. Inside `KytyPlus.app`, the executable is in `Contents/MacOS`.

```bash
./kyty_emulator --game "$HOME/Games/MyGame"
./kyty_emulator --game "$HOME/Games/MyGame/eboot.bin"
./kyty_emulator --help
```

For a direct executable, its parent folder becomes `/app0`. The executable must be a supported Prospero ELF for native PS5 execution. Generic System V OSABI homebrew ELFs may be rejected with an OSABI error.

## Package installation

Use the launcher's **Install Package (.pkg)** option for legally obtained supported packages. The project includes PKG/PFS parsing and exposes `--install-pkg`; consult `--help` in your specific build for arguments. Package extraction and game execution are separate steps. After extraction, check for the expected game folder and executable, then test the game. If extraction fails, include the package type and error in your report and keep the original files.

## PS4 delegation

PS4 executables may be detected and launched through the bundled shadPS4 subprocess. The PS4 backend may need a legally dumped `sys_modules` set supplied by the user; use the [shadPS4 documentation](https://github.com/shadps4-emu/shadPS4) for its requirements. KytyPlus does not ship those modules. PS4 results must be reported separately from native PS5 compatibility.

## Before testing

Record the title ID, game update version, emulator release, platform and backend. Keep the full game directory, use a local disk when possible and retain the log. See [Compatibility](https://github.com/Coder787-source/KytyPlus/wiki/Compatibility) and [Reporting Bugs](https://github.com/Coder787-source/KytyPlus/wiki/Reporting-Bugs).
