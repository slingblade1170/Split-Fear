# Split Fear
**Local campaign co-op for Resident Evil Revelations 2 on Windows Steam** · by Slingblade1170

[Download Split-Fear-Local.zip](https://github.com/slingblade1170/Split-Fear/releases/download/v1.0.0/Split-Fear-Local.zip)

Play on one PC with keyboard and mouse for P1 and an XInput controller for P2. Wide stacked fills the display with two horizontal views. It centers the crosshairs, moves equipment HUDs to the right and lets Moira interact with A or X while Claire keeps walking.

## Install

1. Run your own Steam copy once. Set **Fullscreen OFF**, select your desktop resolution and quit. Back up saves and settings. Copy the game folder to a writable location outside Steam. **The copy still shares Steam saves and Capcom settings.**
2. Install [dolbaras's Revelations 2 Co-op 0.3.5](https://github.com/dolbaras/revelations2-coop/releases/tag/v0.3.5) in the copy. Its `dinput8.dll` goes beside `rerev2.exe`.
3. Get [ThirteenAG's Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases), **32-bit x86** (tested with 7.8.0). Rename the loader to `winmm.dll` before copying it beside the EXE. Keep both DLLs. Disable FusionFix and competing input or layout plugins.
4. Extract **Split-Fear-Local.zip** beside the EXE, merging the scripts folder. Back up any files with matching names first. Keep `Layout.ini` with `Mask=1`.
5. Sign into Steam and run **Play-Local.cmd** from the copy. Allow about 12 seconds for initialization. Start the campaign and press **Start** on P2's controller. Choose **Wide stacked** if needed.

## Camera controls

Press **F9** to open or close the panel, **F8** to select a row, and **+ / -** to change it by five points. Hold **Ctrl** for one-point steps. Pause first if desired. Mouse aim (RMB), controller aim (LT) and each player's turn speed are independent. All start at 100%, range from 10% to 300% and save to `Ghost.ini`. Controller speed remains limited by the game.

## Compatibility and troubleshooting

- The launcher requires Steam build **3658995** and the exact co-op 0.3.5 DLL. It checks both hashes because the plugins patch version-specific addresses in memory. If it stops, check versions and filenames. Never bypass the checks.
- Tested at 4K (3840 x 2160) on one display, with 3840 x 1080 per player. Other resolutions, fresh installs on other PCs and online play are unverified. Wide stacked replaces the side-by-side option. Exclusive fullscreen can crash.
- Prompts switch with input but share a device selection. Simultaneous player-specific icons aren't guaranteed. If Claire stops when P2 interacts, restore the included Layout.ini.
- Startup redirects requests to the Capcom endpoint rerev2fr.capcom.co.jp to a reserved invalid domain with a short timeout. A brief connection message may appear. Services using that endpoint are unavailable.
- **DLSS 5 is optional and installed separately by the user.** Split Fear does not bundle, inject or configure it. Three passes were tested with a separate RenoDX setup. Test co-op first without it.
- If F9 does nothing, check that all three ASI files are directly inside scripts and that the x86 loader is named winmm.dll. Report the resolution, build and steps to reproduce in Issues. Remove personal details from logs.

## Remove

Quit and remove the files listed in the mod ZIP plus generated Ghost.ini and Ghost.log from the copy. Restore any backups. Leave unrelated scripts and the two separately installed dependencies alone.

## Credits and download verification

Split Fear by **Slingblade1170**. Input routing, split-screen hooks and HUD routines rely on **dolbaras**. ASI loading by **ThirteenAG**. Unofficial fan mod. No Capcom game files, third-party DLLs, personal saves or DLSS components are included.

SHA-256 for Split-Fear-Local.zip

`393A511AE4995C04226DAC2537D08EDFA28FF15E7CD630E131ECC102D027FAF2`

