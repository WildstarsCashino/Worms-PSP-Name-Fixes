# Worms PSP Name Fixes v1.0

Community CWCheat patches for missing in-game worm names in PPSSPP 2.0. Tested by the project author on Android with Vulkan. All three supported releases were reported to display names after enabling their respective patches.

| Game | Game ID | Version |
| --- | --- | --- |
| Worms: Open Warfare | ULES00268 | Europe 1.01 |
| Worms: Open Warfare 2 | ULES00819 | Europe 1.01 |
| Worms: Battle Islands | NPUH10045 | USA 1.01 |

## Install

1. Extract the ZIP. Find the folder matching your game.
2. Back up your existing cheat file. Copy the included INI into the PSP/Cheats folder inside your PPSSPP memory stick location. Keep the game-ID filename exactly as supplied. If you already have cheats, append the new _C0 and _L lines instead of replacing your file.
3. Enable cheats in PPSSPP, launch the game, and enable the Name Fix v1.0 cheat in the pause menu.
4. Fully restart the game if necessary, then start a new match with Vulkan. Do not rely on a save state made before the cheat was applied.
5. To undo the changes, disable the cheat and fully restart emulation (do not reload a patched save state).

## Scope and limitations

These are revision-specific runtime workarounds, not an official PPSSPP fix. Vulkan was tested on one Android device. OpenGL after patching, additional platforms, other game revisions, long-session stability and formal performance benchmarks remain unverified. The fixes do not require the software renderer; the readback can still incur some overhead. The code contains original-instruction checks to reduce the chance of applying it to an incompatible revision, but those checks are not a guarantee.

## Technical summary

Investigation identified a framebuffer-to-CPU texture conversion path that can read stale pixels when hardware rendering is enabled. The original game's name texture is generated from the framebuffer and converted to RGBA with intensity-based alpha. A comparison of software and Vulkan GE frame dumps in Open Warfare showed valid text pixels versus missing text in the generated texture (128 x 256, guest RAM 0x09A78F10 in the supplied sample).

The patches redirect the CPU conversion to RAM populated using the game's existing sceDmacMemcpy import, making the GPU-to-memory copy visible to PPSSPP's memory-copy handling. They preserve the original conversion logic or its equivalent. Open Warfare and Open Warfare 2 reuse an enlarged scratch buffer; Battle Islands uses an adapted routine with scratch allocation and cleanup. This evidence supports a missing or stale framebuffer readback, but does not conclusively establish the emulator-side root cause.

See upstream [issue #12380](https://github.com/hrydgard/ppsspp/issues/12380) and [PR #13938](https://github.com/hrydgard/ppsspp/pull/13938), which investigated the text conversion hook previously.

## Reporting problems

Please include game ID/version, PPSSPP build, operating system, GPU/backend, whether a fresh match was started, whether the labels persist in later rounds, and whether audio/performance change. Do not upload copyrighted game images or ROMs.

This is an independent community workaround and is not affiliated with Team17, Sony, or the PPSSPP project. No ROMs, game saves, or emulator binaries are included.
