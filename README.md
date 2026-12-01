# TotK Recomp

**TotK Recomp** is a static recompilation of *The Legend of Zelda: Tears of the Kingdom* (Nintendo Switch, 2023) into a native x86-64 application for Windows and Linux ([docs/architecture.md](docs/architecture.md)).

> [!IMPORTANT]
> **No game files are included.** You need your own legally obtained copy of *Tears of the Kingdom*, dumped from your own console: the base game and the 1.1.0, 1.2.1 or 1.4.3 update. Instructions for obtaining those files will not be provided.
>
> The game is built from your files on your machine, so the result contains the game. It is for your own use. Do not share it.

## ZGW and UltraCam compatibility fork

This is an unofficial, source-only fork of [valentderah/totk-pc-recomp](https://github.com/valentderah/totk-pc-recomp).
It adds runtime and generator fixes needed by **Zelda Gone Wild (ZGW) 1.0.7** and its bundled **UltraCam Calamity
3.5.0 BETA TEST**. No Nintendo game content, mod downloads, keys, saves, generated game code or playable binaries
are included. Obtain the game and mods separately under their respective terms. The MIT license covers this
project's code; it does not license Nintendo's content or the mods.

Verified configuration: **TotK 1.2.1, Linux x86-64-v3 (AVX2/FMA)**. Both bundled plugins load (82 UltraCam hooks and
102 ZGW hooks). Save loading, rendering, ordinary controls, and repeated freecam entry, translation, elevation,
rotation and exit were tested. This is limited compatibility testing, not a full playthrough. Windows, x86-64-v2,
other game updates and other mod versions have not been verified with these changes. UltraCam's optional network
console is offline, and its raw keyboard/mouse/touchscreen input is not implemented; controller input works,
including the recomp's keyboard bindings that emulate a controller.
[Test results and known limitations](docs/zgw-validation.md) are recorded separately.

The changes support SDK entry hooks and native originals, preserve caller addresses through import observers,
implement shared process-memory aliases on Linux, and fix original-function recursion and an upper-lane FMOV
write in generated C. Preserving the caller address is necessary for UltraCam to read its own controls while it
suppresses the game's input during freecam. See [mod support](docs/mods.md#code-plugins-exefs-subsdk) for details.

### Compile with ZGW on Linux

Use this fork's source for **both** the runtime and the generator. An upstream setup AppImage or its prebuilt
`libtotkrt.a` does not contain these fixes. The commands below build the runtime from source and deliberately omit
`--runtime-lib`. Do not mix an older setup's automatic rebuild with this build; rebuild with these commands when
you change the mod. No custom setup release is provided by this fork.

1. Clone this fork and follow [Building from source](docs/building.md), including its Linux toolchain requirements,
   Python environments, `config.local.toml`, extraction/verification of your own **1.2.1** game files, and shader
   translator build. The examples below assume the default extracted paths `build/extracted/v121/exefs` and
   `build/extracted/v121/romfs`. If you use another work directory, adjust the paths throughout.

   ```sh
   git clone https://github.com/pikenrover/totk-pc-recomp.git
   cd totk-pc-recomp
   ```

2. Create the private build folders, then unpack your separately obtained ZGW 1.0.7 installation so it has this
   layout. Keep the mod folder name and plugin order unchanged between the service run and the final build. Use
   the UltraCam bundled with this mod; do not add a second UltraCam plugin alongside it.

   ```sh
   mkdir -p 'build/zgw/mods/Zelda Gone Wild' build/zgw/build-cache
   mkdir -p build/zgw/profile/sdcard/UltraCam/TOTK/Config
   ```

   ```text
   build/zgw/mods/Zelda Gone Wild/
     exefs/
       subsdk1                 # bundled UltraCam
       subsdk2                 # ZGW
       ...                     # the mod's ExeFS patch files
     romfs/
       ...                     # the mod's assets
   ```

   Copy your mod's working UltraCam configuration into
   `build/zgw/profile/sdcard/UltraCam/TOTK/Config/`. A Switch/emulator SD-card path beginning with
   `UltraCam/TOTK/Config/` maps to that folder. Keep the supplied files, including `Inputs.yaml`, rather than
   replacing them with only the settings below. The verified configuration uses these values in `Heap.ini`:

   ```ini
   [HeapScale]
   TextureHeap = 1.13
   RSDB = 1.10
   GameUI = 1.01
   ```

   Set `AutoConnect = False` under `[Console]` in `Console.ini`. The larger RSDB heap is needed for ZGW's added
   records. These are settings to edit in your own configuration, not a redistribution of the mod's config files.

3. Collect ZGW's ExeFS patches, lift the game and its two plugins, and build an initial executable for the plugin
   service runs. Run these commands from the repository root in Bash. They assume the Python environments and
   compiler dependencies from step 1 are ready.

   ```sh
   ZGW_EXEFS="$PWD/build/extracted/v121/exefs"
   ZGW_ROMFS="$PWD/build/extracted/v121/romfs"
   ZGW_MODS="$PWD/build/zgw/mods"
   ZGW_PROFILE="$PWD/build/zgw/profile"
   ZGW_PLUGINS="$ZGW_MODS/Zelda Gone Wild/exefs/subsdk1,$ZGW_MODS/Zelda Gone Wild/exefs/subsdk2"

   .venv/bin/python tools/exefs_patches.py \
     --exefs "$ZGW_EXEFS" --mods "$ZGW_MODS" \
     --patches recomp/patches-v121.txt --out build/zgw/patches-exefs.txt \
     --status build/zgw/build-cache/exefs.status --data build/zgw/build-cache/exefs.data

   .venv/bin/python recomp/gen.py \
     --exefs "$ZGW_EXEFS" --plugins "$ZGW_PLUGINS" \
     --patches build/zgw/patches-exefs.txt --out generated/zgw

   .venv-py314/bin/python tools/make_romfs_patches.py --version v121

   .venv/bin/python tools/build_game.py --version v121 --cpu v3 \
     --gen generated/zgw --out build/zgw \
     --exefs "$ZGW_EXEFS" --romfs "$ZGW_ROMFS" --profile "$ZGW_PROFILE"
   ```

4. Run and validate each plugin's constructor twice. This discovers the hooks from your local files and generates
   the patch sets; no precomputed game-derived hook record ships in the repository.

   ```sh
   .venv/bin/python tools/exefs_plugins.py \
     --exe build/zgw/totk --out build/zgw/plugin-service \
     --mods "$ZGW_MODS" --exefs "$ZGW_EXEFS" \
     --patches build/zgw/patches-exefs.txt --patches-out build/zgw/patches-plugins.txt \
     --status build/zgw/build-cache/plugins.status --entries-out build/zgw/plugin-entries.txt
   ```

   Both plugins must be accepted before continuing. The tested files report 82 and 102 hooks. A refused plugin's
   reason is in the output and `plugins.status`; do not force it on. If the tool reports missing function entries
   in `plugin-entries.txt`, use the installer's entry-discovery procedure in `installer/steps.py` rather than
   editing generated C. That was not required by the tested ZGW 1.0.7 installation.

5. Lift again with those validated hooks, build the final executable, and check its runtime:

   ```sh
   .venv/bin/python recomp/gen.py \
     --exefs "$ZGW_EXEFS" --plugins "$ZGW_PLUGINS" \
     --patches build/zgw/patches-plugins.txt --out generated/zgw

   .venv/bin/python tools/exefs_patches.py \
     --exefs "$ZGW_EXEFS" --status build/zgw/build-cache/exefs.status \
     --data build/zgw/build-cache/exefs.data --folded generated/zgw/main/folded.txt

   .venv/bin/python tools/build_game.py --version v121 --cpu v3 \
     --gen generated/zgw --out build/zgw \
     --exefs "$ZGW_EXEFS" --romfs "$ZGW_ROMFS" --profile "$ZGW_PROFILE"

   cp totk.ini.example build/zgw/totk.ini
   build/zgw/totk --selftest
   build/zgw/totk --probe-kernel
   ```

   Set `mods_rebuild = off` under `[mods]` in `build/zgw/totk.ini` for this manual build. To prepare shaders, follow
   [the shader preparation step](docs/building.md#build), placing your locally built `totk_xlate` and its `.id`
   beside `build/zgw/totk`, then run:

   ```sh
   .venv-py314/bin/python tools/prepare_shaders.py build/zgw --version v121 \
     --exefs "$ZGW_EXEFS" --romfs "$ZGW_ROMFS"
   build/zgw/totk
   ```

   Back up your saves before importing them into the profile. At startup, confirm both plugins have their hooks
   enabled in `build/zgw/logs/totk.log` and that the mod is enabled with its code on the Mods tab. The supplied
   `Inputs.yaml` uses **ZL + Down** to enter and exit freecam; the sticks move/rotate it and L/R lower/raise it.
   Release the shortcut fully between toggles. Test that normal character controls return after exiting.

### Sharing and contributing these changes

Publish source changes, tests and build instructions with the existing MIT license and third-party notices.
Keep `build/`, `generated/`, local game/mod files, configuration containing personal paths, credentials, saves,
plugin-service `.img` dumps, shader caches, and the compiled game executable out of commits and release uploads.
The local build includes game- and mod-derived code and is not a redistributable artifact of this fork.
Run `python tools/check_content.py --staged` before committing and review the staged diff; the content guard is a
check against accidental inclusion, not a legal determination. The mod authors retain their own rights and terms.

## Status

Early development. The game is playable on Windows and Linux; visual bugs and crashes are still expected.

Report problems as issues, following [CONTRIBUTING.md](CONTRIBUTING.md).

## Features

- Native code, not emulation
- Game updates 1.1.0, 1.2.1 and 1.4.3; 1.2.1 and 1.4.3 saves carry over between them
- Takes NSP and XCI game files, and compressed NSZ and XCZ as they are: the setup unpacks them itself
- 60 fps by default; up to 144 fps or the monitor's refresh rate (experimental)
- Custom resolutions (1080p, 2k...), supersampling and AMD FSR 1 upscaling
- NVIDIA DLSS / DLAA on RTX GPUs: the setup downloads `nvngx_dlss.dll` from NVIDIA's DLSS SDK repository
  (github.com/NVIDIA/DLSS, NVIDIA RTX SDK license) when it finds an RTX GPU; untick it in the setup to skip it
- AMD FSR 3.1 on any GPU, and AMD FSR 4 on Windows on the Radeon GPUs AMD's FSR SDK libraries support, in the same
  modes as DLSS: for FSR 4 the setup downloads AMD's signed FSR SDK libraries
  (github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK, AMD FSR SDK license), ticked by default with an AMD GPU
- HDR10 output with peak, game and HUD brightness settings
- Ultrawide monitors, 21:9 and 32:9 (2560x1080, 3440x1440, 3840x1600, 5120x2160, 3840x1080, 5120x1440, 7680x2160):
  the camera sees the whole width, the map and the loading screen fill it without bars or stretching, and the HUD sits
  at the screen's edges or in the middle 21:9 or 16:9 (`hud_width`)
- Other screen shapes from 4:3 to 32:9, each with the camera and the interface in that shape: 16:10 (Steam Deck,
  handhelds), 3:2 (Surface, Framework), 4:3 (iPads, CRT monitors) and phones (19.5:9, 20:9) for streaming; on shapes
  narrower than 16:9 the view can keep the 16:9 width (`vert_plus`, off by default)
- Anisotropic texture filtering up to 16x, for sharp ground into the distance
- In-game settings menu (F1) and performance overlay (F10)
- Play time across runs on the Game tab of the settings menu, kept in `playtime.txt` next to the saves
- Discord Rich Presence ("Playing TotK Recomp" with the play time), off by default, own application id supported
- Setup in 12 languages, in-game menu in 12 ([Languages](#languages))
- Keyboard, mouse and gamepad with remapping, rumble and gyro
- Stereo or 5.1 surround sound output
- Xbox and PlayStation button prompts: Xbox's LB, RB, LT, RT, Menu, View and A, B, X, Y, or PlayStation's ○ × △ □, L1, R1, L2, R2, Options and Share, as labelled on the button to press, with either button layout
- Shaders prepared at install instead of during play
- Mods made for emulators: unpack a mod into the `mods` folder next to `totk.exe`; switch and order them in the menu. RomFS
  mods, TKMM's merged output and ExeFS code patches (`.ips`, `.pchtxt`) work; the game rebuilds itself for code patches
  ([docs/mods.md](docs/mods.md)). HD texture packs work: the port grows the texture heap a pack asks for by itself. Tested
  with the HDPacks.com 4K Texture Pack v1.0 on 1.4.3 and 1.2.1; other packs come with no guarantee
- Atmosphère cheats: put a cheat file into a mod and switch its cheats in the menu ([docs/cheats.md](docs/cheats.md))

## Languages

The game keeps the text and voices of every language it shipped with. The port's own setup and in-game menu (F1) come
in these; both follow the Windows display language, and the menu has its own choice on its Menu tab. A Traditional
Chinese Windows gets the Simplified Chinese setup and menu.

| Language | Setup | In-game menu |
|---|:---:|:---:|
| English | ✅ | ✅ |
| Русский | ✅ | ✅ |
| Português (Brasil) | ✅ | ✅ |
| 简体中文 | ✅ | ✅ |
| Deutsch | ✅ | ✅ |
| Français | ✅ | ✅ |
| Español | ✅ | ✅ |
| Italiano | ✅ | ✅ |
| Nederlands | ✅ | ✅ |
| 日本語 | ✅ | ✅ |
| 한국어 | ✅ | ✅ |
| Tiếng Việt | ✅ | ✅ |

Spotted a clumsy phrase, or want your language added? The setup texts are in `installer/text/<language>.json`, the
menu texts in `runtime/ui_text.c`; open an issue or a pull request ([CONTRIBUTING.md](CONTRIBUTING.md)). Fixes from
native speakers are welcome.

## Planned

- VRR

## Installing

### Windows

Requirements: Windows 10 or later, an x86-64 CPU with SSE4.2 (AVX2/FMA machines get a faster build), a GPU with Vulkan 1.3 (`VK_EXT_external_memory_host` recommended: without it the game copies its memory pools and runs slower), about 36 GiB free during setup (20 GiB after).

1. Download `TotK-Setup-<version>-windows.zip` from [Releases](../../releases/latest) and unpack it.
2. Start `TotK-Setup.exe`. If SmartScreen warns about an unsigned app, choose *More info*, then *Run anyway*.
3. Pick your game files, the language and an install folder, and press *Start*. The setup builds the game once. With
   an NVIDIA RTX GPU it also downloads NVIDIA DLSS, unless you untick *Download NVIDIA DLSS*; turn DLSS on in the
   menu (F1). With *Download AMD FSR 4* ticked (the default with an AMD GPU) it downloads AMD's FSR SDK libraries;
   in the menu, pick *AMD FSR 4* as the *3D scene upscaler*.
4. Play `totk.exe` from the install folder.

### Linux

Requirements: as on Windows, plus Linux 6.7 or later and glibc 2.34 or later (Ubuntu 22.04, Debian 12, Fedora 35, SteamOS 3).

1. Download `TotK-Setup-x86_64.AppImage` from [Releases](../../releases/latest), or build it ([docs/installer.md](docs/installer.md), "Linux release").
2. Make it executable (`chmod +x TotK-Setup-x86_64.AppImage`) and start it. On a Steam Deck, do this in Desktop Mode.
3. Pick your game files, the language and an install folder, and press *Start*.
4. Play `totk` from the install folder.

To update, run a newer setup on the same folder; saves and settings are kept. Settings are in the in-game menu and in `totk.ini` ([totk.ini.example](totk.ini.example) lists every key). Controls: [docs/controls.md](docs/controls.md).

## Credits

TotK Recomp builds on the projects below. What was taken from each, with its license, is listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

- [LAS Recomp](https://github.com/peiikai/LASRecomp)
- [MacNativeGames](https://github.com/ly05010419/MacNativeGames)
- [d2r-mobile](https://github.com/jhaizhou-ops/d2r-mobile) and [nxnative](https://github.com/seedds/nxnative)
- [SavageWindRecomp](https://github.com/Revivedx/SavageWindRecomp)
- [Ryujinx](https://github.com/Ryujinx/Ryujinx)
- [deko3d](https://github.com/devkitPro/deko3d)
- [hactool](https://github.com/SciresM/hactool)
- [SDL 3](https://libsdl.org), [Dear ImGui](https://github.com/ocornut/imgui), [AMD FSR 1](https://github.com/GPUOpen-Effects/FidelityFX-FSR), [Vulkan Memory Allocator](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator), [libopus](https://opus-codec.org), [libvpx](https://chromium.googlesource.com/webm/libvpx), [Zstandard](https://github.com/facebook/zstd)
- [Switchbrew](https://switchbrew.org) and the Switch homebrew community

## License

The project's own code is under the [MIT License](LICENSE); third-party code keeps its own license ([THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)). The license grants nothing for Nintendo's game.

TotK Recomp is an independent, non-commercial fan project, not affiliated with or endorsed by Nintendo. *The Legend of Zelda*, *Tears of the Kingdom* and *Nintendo Switch* are trademarks of Nintendo.

## Building from source

[docs/building.md](docs/building.md) lists the toolchain and the steps. Everything the build writes stays under `build\` and `generated\`, which git ignores; run `tools/check_content.py` before a commit. Testers: [docs/tester-guide.md](docs/tester-guide.md).

Most of the code and documentation is written by AI coding agents (Claude Code) under the maintainer's direction; the maintainer plays every build and decides what is merged. [AGENTS.md](AGENTS.md) holds the rules they work under.
