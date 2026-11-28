# Better GH3 – WiitarThing Guitar Fix

A small compatibility patch for **Better GH3** users whose Wii Guitar Hero guitar is connected through **WiitarThing 2.7** and is exposed to Windows as an Xbox 360-compatible XInput gamepad.

## What problem does this fix?

The issue this project addresses is incorrect guitar input recognition in Better GH3 when using the tested WiitarThing setup. The symptoms included:

- Pressing the **green fret** registered as the **orange fret**.
- Pressing the **orange fret** registered as the **red fret**.
- Pressing either the **green or orange fret also triggered a strum input**, causing unintended strumming during gameplay.

The guitar and WiitarThing were functioning correctly outside Better GH3. The problem was specific to how the game setup identified and interpreted the virtual controller.

## What does the fix do?

This project modifies [xinputemu](https://github.com/sanjay900/xinputemu), based on its **v1.9** source, to recognise the XInput device ID reported by the tested WiitarThing setup:

- Vendor ID: `045e`
- Product ID: `028e`

The existing xinputemu WiitarThing special case checked a different ID (`1430:4734`). This patch adds `045e:028e` to that same subtype override, so xinputemu reports the proxied controller as an alternate Guitar Hero guitar.

**The fix changes controller subtype recognition; it does not remap individual buttons or axes.**

## Tested configuration

The fix was confirmed working by the maintainer on:

- Better GH3 full package v1.1 (32-bit game)
- WiitarThing v2.7
- Wii Guitar Hero World Tour guitar connected over Bluetooth through WiitarThing

The maintainer verified all five frets, up/down strumming and whammy during songs.

**This is a narrowly tested compatibility change, not a guarantee for every Wii guitar, Bluetooth adapter, WiitarThing version, or Better GH3 build.** Other controllers that happen to report the same XInput ID could also receive the guitar subtype override.

## Installation

Download the ready-to-use ZIP from the [v1.0.0 GitHub Release](../../releases/tag/v1.0.0).

1. Close Better GH3 and WiitarThing.
2. Open the Better GH3 game folder (the folder containing `GH3.exe`).
3. Back up the existing `xinput1_3.dll` and `xinput9_1_0.dll`.
4. Extract the two replacement DLLs from the release ZIP into that folder, allowing replacement.
5. Keep the existing `input_config.ini` from the Better GH3 package. It should retain the GH3 settings:
   ```ini
   [overrides]
   force_gh_guitar=1
   override_wireless=1
   ```
6. Start WiitarThing, connect the guitar, then launch Better GH3.

To roll back, close the game and restore the two DLLs from your backups.

## Build from source

The patch file in `patches/` is intended for the xinputemu v1.9 source tree.

1. Obtain the upstream source at the `v1.9` tag: https://github.com/sanjay900/xinputemu/tree/v1.9
2. Apply `patches/wiitarthing-045e-028e.patch` from the root of that source tree.
3. Build the 32-bit targets with the project's documented MinGW-w64 toolchain and Makefile.
4. Use the GH3 configuration (`input_config_gh3.ini`) as `input_config.ini` beside the game.

The tested local build used MSYS2 MINGW32 and `i686-w64-mingw32-gcc`. The upstream Makefile's incremental link recipes may omit unchanged prerequisites when relinking; if a relink fails with missing XInput symbols, remove the relevant output DLL and its matching XInput object file, then rerun `make 32bit`.

## Source and licensing

This project is a modification of xinputemu by sanjay900:
https://github.com/sanjay900/xinputemu

Upstream source version: **v1.9**.

The upstream project is distributed under the GNU Lesser General Public License v3 with additional permissions. The upstream `LICENSE` text is retained here as `LICENSE`, and the GNU GPL v3 text is included as `COPYING`. See both files for the applicable terms. The source patch is provided so users can inspect and reproduce the modification.

This repository is an independent community compatibility patch and is not affiliated with or endorsed by the Better GH3, WiitarThing, or xinputemu maintainers.

## Source files and integrity

A full modified copy of the upstream v1.9 input source is also included at [`source/dinput_input.c`](source/dinput_input.c). The minimal, reviewable change is in [`patches/wiitarthing-045e-028e.patch`](patches/wiitarthing-045e-028e.patch).

SHA-256 checksums for the v1.0 release binaries:

- `xinput1_3.dll`: `f02db3ca3d08fe80a5b25be79d988d7ce4013330283f50a4e025d2b7ad508c6c`
- `xinput9_1_0.dll`: `6f8e8020a4a608e438117ffd1bbc9bb412dd2460897a668d36ddcdd531dacb1d`

The release binaries are 32-bit x86 DLLs. The `LICENSE` and `COPYING` files accompany the source and document the upstream licence terms.
