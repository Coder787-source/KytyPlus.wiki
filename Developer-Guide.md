KytyPlus emulates PS5 guest behavior through a C++20 codebase, including an HLE runtime and a Vulkan 1.3 graphics backend. HLE (high-level emulation) implements the guest APIs titles call. The graphics backend translates guest GPU work into commands the host can execute.

| Area | Source |
|---|---|
| Shader decode, IR and SPIR-V | [src/graphics/shader/recompiler](https://github.com/Coder787-source/KytyPlus/tree/main/src/graphics/shader/recompiler) |
| Guest GPU commands/state | [src/graphics/guest_gpu](https://github.com/Coder787-source/KytyPlus/tree/main/src/graphics/guest_gpu) |
| Host GPU/renderer | [src/graphics/host_gpu](https://github.com/Coder787-source/KytyPlus/tree/main/src/graphics/host_gpu) |
| HLE libraries | [src/libs](https://github.com/Coder787-source/KytyPlus/tree/main/src/libs) |
| Test cases | [tests](https://github.com/Coder787-source/KytyPlus/tree/main/tests) |
| Build and release | [.github/workflows/build.yml](https://github.com/Coder787-source/KytyPlus/blob/main/.github/workflows/build.yml) |

## Shader correctness

The recompiler translates guest shader instructions through IR passes into SPIR-V. The guest architecture is AMD RDNA-family based. Consult the [AMD RDNA 2 ISA guide](https://docs.amd.com/v/u/en-US/rdna2-shader-instruction-set-architecture) for instruction semantics. Validate signedness, EXEC masks, helper invocations, subgroup widths, resource bindings, memory visibility and output side effects.

Wave64-to-Wave32 lowering uses a combination of split logical execution and recognizable reductions. Do not treat two logical register halves as 64 distinct rasterized fragments. General cross-subgroup fragment execution remains an unresolved architecture problem. Keep native Wave64 and non-fragment paths in regression coverage. See [macOS and MoltenVK](https://github.com/Coder787-source/KytyPlus/wiki/macOS-and-MoltenVK).

## HLE and legal boundaries

Implement guest APIs from lawful behavioral research and documented interfaces. Maintain the guest ABI, structure layout, ownership, pointer validation and error codes. For each generated export or fallback, verify its behavior before counting the API as implemented. Do not commit Sony proprietary module binaries, copied proprietary implementation code, games or keys.

## Testing and release process

1. Reproduce the issue with exact build and title version.
2. Write a focused fix with a case that would fail before the change.
3. Build affected targets and execute appropriate unit/CPU tests; validate generated SPIR-V where applicable.
4. Test real hardware when GPU correctness or performance is involved; keep an A/B baseline.
5. Record what was tested and what remains unknown.

The [build workflow](https://github.com/Coder787-source/KytyPlus/blob/main/.github/workflows/build.yml) builds Windows, Linux and macOS. Publishing requires all three archives. A pushed version tag can trigger a release, while a main-branch build publishes only when its computed tag matches `KYTY_PUBLISH_RELEASE`. MoltenVK binary caching applies from v6.7 and saves CI work when the driver and toolchain inputs match. CMake CPU regression tests can be run locally using [Building from Source](https://github.com/Coder787-source/KytyPlus/wiki/Building-from-Source).

## Contributing

Read [CONTRIBUTING.md](https://github.com/Coder787-source/KytyPlus/blob/main/CONTRIBUTING.md) and match surrounding style. Keep pull requests focused and avoid unrelated changes. Disclose meaningful AI assistance and verify contributions. Do not commit `_Build/`, proprietary guest data or release archives. For formatting, install and use the repository's pre-commit hooks where appropriate.
