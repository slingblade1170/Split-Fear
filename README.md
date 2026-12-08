# Split Fear

Local split-screen campaign co-op for **Resident Evil Revelations 2** on Windows Steam. By **Slingblade1170**.

[Download Split Fear](https://github.com/slingblade1170/Split-Fear/releases/latest) · [Changelog](CHANGELOG.md)

## Features

| Feature | What you get |
| --- | --- |
| Full-screen co-op at up to 4K | **Wide stacked** fills a 16:9 display with two borderless top-and-bottom views. At 3840 × 2160, each player gets a 3840 × 1080 view. Leave the game's **Fullscreen** option off to use borderless mode. |
| Keyboard and mouse + controller | Player 1 uses keyboard and mouse. Player 2 joins with **Start** on an XInput controller. Player 2's **A** and **X** interactions work while Player 1 keeps moving. The campaign input fix covers Claire and Moira as well as Barry and Natalia. |
| Independent camera sensitivity | The **F9** in-game panel adjusts mouse aim, mouse turn, controller aim and controller turn separately. Settings autosave. |
| Split-screen HUD | Centers the crosshairs, places equipment and ammo at the right edge and moves the minimap to the top right of each view. Damage and doorway fade overlays span the width of the affected view. |
| Per-player prompts and inventory | Gameplay and inventory prompts follow the player who owns them. Shared menus follow the last input device. Player 2 can use their controller to navigate inventory while Player 1 keeps walking. |
| Player 2 lockpicking | Player 2 moves the lockbox indicator with the controller. With vibration enabled, the mod sends rumble near the sweet spot and a longer pulse when a lock sets. |
| Faster startup | Short-circuits the startup check against Capcom's RE NET endpoint. A brief connection message may still appear. Steam sign-in is still required. |

## Install

1. Run your Steam copy of **Resident Evil Revelations 2** once. Set **Fullscreen** to **Off** and select your desktop resolution. Quit, back up your saves and settings, then copy the game folder to a writable location outside Steam. The copy shares your Steam saves and Capcom settings.
2. Install [dolbaras's Revelations 2 Co-op 0.3.5](https://github.com/dolbaras/revelations2-coop/releases/tag/v0.3.5) in the copy. Its `dinput8.dll` belongs beside `rerev2.exe`.
3. Install [ThirteenAG's Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases) **32-bit x86** (tested with 7.8.0) as `winmm.dll` beside the EXE. Keep both DLLs. Disable FusionFix and other plugins that change input or split-screen layout in this copy.
4. Download **Split-Fear-Local.zip** from [Releases](https://github.com/slingblade1170/Split-Fear/releases/latest). Extract it beside `rerev2.exe` and merge the `scripts` folder. Back up existing files with matching names before overwriting them. Keep `Mask=1` in `Layout.ini`.
5. Sign in to Steam and launch **Play-Local.cmd**. Give the mod about 12 seconds to initialize. Start or continue the campaign, then press **Start** on Player 2's controller. Select **Wide stacked** in the co-op layout options if needed.

### Update from 1.0.0

Close the game and extract the new ZIP into your existing modded copy. Merge `scripts` and replace matching Split Fear files. Version 1.1.0 adds `scripts\SeatWidth.asi`. Your sensitivity settings are stored in `Ghost.ini`, which sits beside the EXE. Launch again with **Play-Local.cmd**.

### Camera controls

| Key | Action |
| --- | --- |
| **F9** | Open or close the camera panel |
| **F8** | Select the next setting while the panel is open |
| **+ / −** | Adjust by five percentage points |
| **Ctrl + / Ctrl −** | Adjust by one percentage point |

Mouse aim applies while holding right mouse button. Controller aim applies while holding LT. Turn speed applies outside those aim modes. Each setting ranges from 10% to 300%, with 100% as the default. Changes apply within about a second. Controller turn speed is limited by the game's maximum stick input.

## Compatibility

- **Steam build 3658995** and the exact **dolbaras Co-op 0.3.5** DLL are required. The launcher checks both files before starting.
- **3840 × 2160** was tested on the author's setup. Use borderless windowed mode for full-display co-op. Exclusive fullscreen can crash. Other resolutions and hardware configurations have had less testing.
- The changes target **local campaign co-op**. The RE NET startup shortcut affects the startup endpoint. Features that need that endpoint may be unavailable.
- The inventory isolation and rumble hooks loaded in the game and passed simulated input checks. A live two-player pass with the latest build is still pending. With a remote controller, rumble depends on whether the remote-play app forwards vibration.
- An optional, separately installed **RenoDX DLSS 5** setup was tested with three passes on the author's machine. Set it up separately if you use it.

If F9 does nothing, check that all four ASI files are directly inside `scripts` and the x86 ASI Loader is named `winmm.dll`. If you report an issue, include your resolution, co-op layout and steps to reproduce it. Remove personal information from any log you attach.

## Remove

Close the game and remove the files listed in the ZIP from your modded game copy. Restore any files you backed up. You can also remove `Ghost.log` and `Ghost.ini` if you want to discard the mod's saved camera settings.

## Credits

- **Slingblade1170** — Split Fear
- **dolbaras** — Revelations 2 Co-op DLL and the local co-op foundation
- **ThirteenAG** — Ultimate ASI Loader

Unofficial fan mod. The ZIP contains Split Fear files only. Get the game, dependency DLLs and optional graphics add-ons from their respective sources.
