Start with the [issue templates](https://github.com/Coder787-source/KytyPlus/issues/new/choose). Choose a bug report for a reproducible emulator failure, a compatibility report for a game result, or a feature request for a proposed change. Search existing reports before opening a duplicate.

## What to include

Copy this reporting checklist into the issue form and fill in the fields from your actual run:

- Emulator release or exact commit and whether official or self-built
- OS version, CPU, GPU, driver, RAM (and MoltenVK/Rosetta on macOS)
- Game title, title ID and game update version
- Backend: native PS5 or delegated PS4
- Settings changed from defaults, output resolution, cold/warm cache
- Reproduction steps from launch to the failure or furthest point reached
- Expected behavior, actual behavior and a sustained FPS range if relevant
- Complete relevant log and final error/stack trace; screenshots of the actual issue when useful

State if the result is from another person rather than your own test. Do not label a title playable solely because it boots to a menu. If reporting a regression, identify the last working build and first affected build, and reproduce with the same game version and hardware.

## Copyable report template

```text
KytyPlus version or commit:
Official release or local build:
OS version, CPU, GPU, driver and RAM:
MoltenVK revision and Rosetta status (macOS):
Game title, title ID and update:
PS5 or delegated PS4 backend:
Changed settings, output resolution and cache state:
Steps to reproduce:
Expected behavior:
Actual behavior and furthest point reached:
FPS range and scene, if relevant:
Last working / first affected build, if known:
Log and screenshots:
```

## Safe attachments

Remove passwords, tokens and unrelated personal information from logs. Keep enough diagnostic detail to reproduce the issue. Do not upload game dumps, copyrighted Sony firmware/modules or keys. Screenshots and logs should only be shared when you have the right to share them.

## Security reports

For serious vulnerabilities, avoid posting exploit details publicly. Follow the [security policy](https://github.com/Coder787-source/KytyPlus/blob/main/SECURITY.md), contact the repository owner or use private vulnerability reporting if enabled. Ordinary rendering bugs and crashes belong in the issue tracker.
