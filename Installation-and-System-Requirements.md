## Requirements

| Component | Requirement |
|---|---|
| CPU | x86-64; Apple Silicon uses the x86-64 macOS build through Rosetta 2 |
| Windows | 64-bit Windows 10 (1803+) or Windows 11, according to the project README |
| Linux | Vulkan-capable x86-64 distribution; CI targets Ubuntu 24.04 |
| macOS | README lists macOS 12+; current CI targets macOS 15 and Xcode 26. Compatibility with older macOS releases is not guaranteed. |
| GPU | Vulkan 1.3-capable GPU and current drivers; macOS uses MoltenVK |
| RAM | 16 GB minimum; 32 GB recommended, particularly for integrated GPUs |
| Storage | Space for the complete emulator installation, legal game files and shader caches |

These requirements describe the emulator and its graphics backend. For a specific game, check reports with the same title ID, update and host GPU in [Compatibility](https://github.com/Coder787-source/KytyPlus/wiki/Compatibility).

## Windows

1. Download the complete `Windows-x64.zip` release asset from [Releases](https://github.com/Coder787-source/KytyPlus/releases).
2. Extract every file into a writable folder such as `C:\KytyPlus`.
3. Run `kyty_launcher.exe` from the extracted folder. Keep the launcher, emulator, DLLs and data together.
4. Add the folder containing your game dumps in global settings and select a detected game.

Official Windows distributions may be unsigned. Verify the download came from the official repository before running it. Do not disable system security or antivirus globally.

## Linux

1. Download the `Linux-x86_64.tar.gz` release asset.
2. Extract it to a writable local directory. For example, in the directory containing the downloaded archive:

   ```bash
   mkdir -p "$HOME/KytyPlus"
   archive=$(find . -maxdepth 1 -name 'KytyPlus-*-Linux-x86_64.tar.gz' -print -quit)
   test -n "$archive" && tar -xzf "$archive" -C "$HOME/KytyPlus"
   ```

   If there are multiple archives, select the intended release explicitly rather than relying on the example's first match.
3. Run `./kyty_launcher` from the extracted installation. Keep the bundled libraries and Qt plugins alongside the binaries.
4. If the emulator reports that it cannot initialize Vulkan, check the active Vulkan driver for your GPU and the error in the startup log. See [Troubleshooting](https://github.com/Coder787-source/KytyPlus/wiki/Troubleshooting).

## macOS

1. Download the complete `macOS-x86_64.zip` release asset.
2. Extract the application and keep the complete installation tree.
3. Open `KytyPlus.app`. On Apple Silicon, install Rosetta 2 through macOS if prompted.
4. Use the bundled MoltenVK driver. See [macOS and MoltenVK](https://github.com/Coder787-source/KytyPlus/wiki/macOS-and-MoltenVK) for known GPU limitations and diagnostics.

If macOS blocks the download, confirm you downloaded the complete asset from the official release page and record the exact message.

## Updating

Extract a new release into a separate folder. Back up saves and configuration before migrating anything. Keep the old release until the new one is tested with the same game/version. If a cache-related issue appears, see [Troubleshooting](https://github.com/Coder787-source/KytyPlus/wiki/Troubleshooting); do not delete saves as a cache-cleaning step.

Once the launcher opens, follow [Games and Packages](https://github.com/Coder787-source/KytyPlus/wiki/Games-and-Packages) to add your first title.
