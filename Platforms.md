# Supported Platforms & Cores

Go-RomM-Sync uses RetroArch (Libretro) cores to launch games. Below is a comprehensive list of supported platforms, their default cores, and compatibility details.

## Emulator Compatibility Table

| Platform | Recommended Core | Extensions | Windows | macOS | Linux | ARM | RetroAchievements | Save Sync | Tested |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **3DO** | `opera_libretro` | .iso, .chd | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Amstrad CPC** | `caprice32_libretro` | .dsk, .sna | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Apple II** | `apple2enh_libretro` | .do, .dsk | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Arduboy** | `ardens_libretro` | .hex, .arduboy | ✅ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ❌ |
| | `arduous_libretro` | .hex | ✅ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ❌ |
| **Arcade** | `fbneo_libretro` | .zip, .7z | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| | `mame2003_plus_libretro` | .zip, .7z | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Atari 2600** | `stella_libretro` | .a26 | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Atari 5200** | `a5200_libretro` | .a52 | ✅ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ❌ |
| **Atari 7800** | `prosystem_libretro` | .a78 | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |
| **Atari Jaguar** | `virtualjaguar_libretro` | .jag | ✅ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ❌ |
| **Atari Lynx** | `handy_libretro` | .lnx | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **ColecoVision** | `gearcoleco_libretro` | .col, .rom | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Commodore 64** | `vice_x64sc_libretro` | .d64, .prg, .t64 | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Commodore Amiga** | `puae_libretro` | .adf, .uae | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Dreamcast** | `flycast_libretro` | .gdi, .chd, .cdi, .cue | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **MSX** | `bluemsx_libretro` | .mx1, .mx2, .rom | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Neo Geo** | `fbneo_libretro` | .zip, .7z | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Nintendo NES** | `nestopia_libretro` | .nes, .fds | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| | `fceumm_libretro` | .nes, .fds | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| | `mesen_libretro` | .nes, .fds | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Nintendo SNES** | `snes9x_libretro` | .sfc, .smc | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| | `bsnes_libretro` | .sfc, .smc | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Nintendo N64** | `mupen64plus_next_libretro`| .z64, .n64, .v64 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| | `parallel_n64_libretro` | .z64, .n64, .v64 | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ |
| **Nintendo GB / GBC** | `gambatte_libretro` | .gb, .gbc | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| | `mgba_libretro` | .gb, .gbc | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| | `sameboy_libretro` | .gb, .gbc | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Nintendo GBA** | `mgba_libretro` | .gba | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| | `vba_next_libretro` | .gba | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Nintendo DS / DSi**| `melonds_libretro` | .nds, .dsi | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| | `desmume_libretro` | .nds, .dsi | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| | `melondsds_libretro` | .nds, .dsi | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| | `noods_libretro` | .nds, .dsi | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Nintendo 3DS** | `azahar_libretro` | .3ds, .3dsx, .elf, .axf, .cci, .cxi, .app | ✅ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ✅ |
| | `citra_libretro` | .3ds, .3dsx, .elf, .axf, .cci, .cxi, .app | ✅ | ❌ | ✅ | ❌ | ❌ | ⚠️ | ✅ |
| **Nintendo GameCube**| `dolphin_libretro` | .gcm, .gcz, .rvz, .iso | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Nintendo Virtual Boy** | `beetle_vb_libretro` | .vb | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Nintendo Wii** | `dolphin_libretro` | .wbfs, .wia | ✅ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ❌ |
| **Nintendo Wii U** | `cemu_libretro`* | .wud, .wux, .rpx | ❌ | ❌ | ❌ | ❌ | ❌ | ⚠️ | ❌ |
| **Neo Geo Pocket** | `mednafen_ngp_libretro` | .ngp, .ngc | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **PC Engine (PCE)** | `mednafen_pce_fast_libretro`| .pce, .sgx | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| | `mednafen_pce_libretro` | .pce, .sgx | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Pico-8** | `retro8_libretro` | .p8, .png | ✅ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ✅ |
| **PlayStation 1** | `pcsx_rearmed_libretro` | .iso, .cue, .chd, .bin | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |
| | `beetle_psx_libretro` | .iso, .cue, .chd, .bin | ✅ | ✅ | ✅ | ❌ | ✅ | ⚠️ | ✅ |
| **PlayStation 2** | `play_libretro` | .iso, .chd | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| | `pcsx2_libretro` | .iso, .chd | ✅ | ✅ | ✅ | ❌ | ✅ | ✅  | ✅  |
| **PlayStation Port.**| `ppsspp_libretro` | .iso, .cso | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Pokémon Mini** | `pokemini_libretro` | .min | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |
| **Sega 32X** | `picodrive_libretro`| .32x | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |
| **Sega CD** | `genesis_plus_gx_libretro` | .cue, .chd, .iso | ✅ | ✅ | ✅ | ✅ | ✅ | ✅  | ✅ |
| **Sega Game Gear** | `genesis_plus_gx_libretro` | .gg | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Sega Genesis** | `genesis_plus_gx_libretro` | .md, .smd, .gen, .msu | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |
| | `picodrive_libretro` | .md, .smd, .gen, .msu | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |
| | `blastem_libretro` | .md, .smd, .gen, .msu | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |
| **Sega Master Sys** | `genesis_plus_gx_libretro` | .sms, .gg | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| | `picodrive_libretro` | .sms, .gg | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **Sega Saturn** | `mednafen_saturn_libretro` | .cue | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **SG-1000** | `smsplus_libretro` | .sg | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ |
| **WonderSwan** | `mednafen_wswan_libretro` | .ws, .wsc | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | ✅ |

*\* Cemu-Libretro currently is having issues with launching games. It is not recommended to use this core at this time.*

## Notes
- **Auto-Download**: The app will attempt to download missing cores from the Libretro buildbot automatically when you click "Play".
- **OS Support**: While most cores are cross-platform, some (like Cemu) have OS-specific limitations.
- **RetroAchievements**: Compatibility depends on both the core and the specific game ROM being recognized by the RetroAchievements database.
- **Save Sync**: The app will attempt to sync saves to RomM. Should be compatible with all cores that support save files but has not been tested on untested cores.
