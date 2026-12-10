# Phantom Blade Zero VFX FPS Fix (Emitter Trim)

> **Experimental, source only.** Made for one heavy effect; there is no release zip, copy the folder as described below.

A small **Phantom Blade Zero performance fix** for FPS drops caused by heavy visual effects. This UE4SS Lua mod turns off only the expensive parts (emitters) of chosen Niagara effects, so the rest of each effect stays visible.

It currently trims one effect: the golden dust cloud at the cracked statue
(`NS_Xigu_Statue_Fissure`, light beams and smoke turned off; sparks and the
glowing crack stay). Measured on an RX 6900 XT at 3440x1440 with FSR Quality:
about 45 FPS without the mod, about 90 FPS with it.

## Requirements

- UE4SS v4.0.0 set up for Phantom Blade Zero (`dwmapi.dll` + `ue4ss\` next to
  `platform\steam\PBZ.exe`).

## Installation

1. Copy the `PBZ_EmitterTrim` folder into `ue4ss\Mods\`.
2. Enable it: add `PBZ_EmitterTrim : 1` to `ue4ss\Mods\mods.txt`, or create a
   file `enabled.txt` containing `1` inside the `PBZ_EmitterTrim` folder.

## Usage

- **F6** toggles the trims on and off (compare FPS with an overlay).
- `ue4ss\UE4SS.log` shows lines starting with `[PBZ_EmitterTrim]`.
- To trim another effect, add a line to the `trims` table in
  `Scripts\main.lua`: the Niagara system asset name and the emitters to turn
  off.

## Uninstall

Delete the `PBZ_EmitterTrim` folder (and its line in `mods.txt`).

## Compatibility

Tested on Steam build 26936481. The mod only changes effects at runtime; game
files and saves are never modified.

## More mods

Other ultrawide fixes and mods: [metankus/Mods](https://github.com/metankus/Mods).
