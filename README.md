# Weeberfall NPCFR JSONs

The NPC Flat Replacer (NPCFR) records for **Weeberfall Pixel Waifu Renaissance**: which Daggerfall Unity NPC gets which sprite, size and portrait, plus the extra data Conversation Mode and Dynamic Portraits read for each NPC.

This repository is where the records are updated and worked on. Pre-Nexus builds are released here first; the Nexus release follows once they have settled.

## Related projects

| Project | What it does |
|---|---|
| [WeeberfallDefinitiveEdition](https://github.com/MasterRoshiHehe/WeeberfallDefinitiveEdition) | The art: replacement NPC sprites and portraits (uncensored build), plus `weeberfall.dfmod`. Needed for the records here to show anything. |
| [WeeberfallSFW](https://github.com/MasterRoshiHehe/WeeberfallSFW) | The safe-for-work art set. |
| [DynamicPortraits](https://github.com/MasterRoshiHehe/DynamicPortraits) | Animated portraits for DFU: moods, reactions, Upper/Lower portraits, click areas. Reads the portrait data in this repo. |
| [DFU-Conversation-Mode](https://github.com/MasterRoshiHehe/DFU-Conversation-Mode) | Oblivion-style conversations: camera zoom, a lit portrait in the world, NPC personalities and reactions. Reads the `ConversationMode` files in this repo. |
| [DFU-Weeberfall-Dev-Tool](https://github.com/MasterRoshiHehe/DFU-Weeberfall-Dev-Tool) | The editor used to make and check these records, and to build the .dfmod files. |

## What is in this repository

| Folder | Contents |
|---|---|
| `FlatReplacements/` | The NPC Flat Replacer records (JSON): region, faction, building type, quality, which flat texture is replaced, the replacement sprite, size and `FlatPortrait`. NPCFR itself reads these. |
| `ConversationMode/` | Sidecar files with the same record names, holding extra per-NPC data that NPCFR ignores: `PortraitFocus` (where the camera and the Upper/Lower portrait spots are), `MouthOverlay` (where the lip-sync mouth goes on the portrait), `NpcTags` and `PortraitTags` (age, race, creature type and similar tags), `Role`, the censored-look keys (`PortraitFocusCen`, `MouthOverlayCen`, `PortraitTagsCen`, `CensoredHide`) and, in newer builds, `BodyMask` / `BodyMaskCen`. |

### Why the Conversation Mode files are needed

[Conversation Mode](https://github.com/MasterRoshiHehe/DFU-Conversation-Mode) matches each sidecar record to the NPC you are talking to by the same texture archive and record as in `FlatReplacements`. It uses `PortraitFocus` to frame the NPC and choose the Upper or Lower portrait, `MouthOverlay` to draw the mouth for lip sync, and `NpcTags` (and `Role`) to choose age, race and creature voices and how the NPC reacts to you. The `...Cen` keys hold the same data for the censored look, which Conversation Mode and Dynamic Portraits use when the Censor setting in the Weeberfall mod is on; `BodyMask` / `BodyMaskCen` describe the NPC's body for newer Conversation Mode versions. Without these files the mod still runs, but it falls back to default framing and has no lip sync or tags for Weeberfall NPCs. Dynamic Portraits reads the same portrait data. Use the current Conversation Mode (0.99.x at the time of writing), Dynamic Portraits (1.13.x) and censor build (1.2.x), as older versions ignore the newer keys. The files are written by the Weeberfall Editor (DFU-Weeberfall-Dev-Tool), so edit them there rather than by hand.

## Requirements

- Daggerfall Unity 1.1.1.
- The NPC Flat Replacer mod.
- The Weeberfall art: the sprites and portraits .dfmod files from [WeeberfallDefinitiveEdition](https://github.com/MasterRoshiHehe/WeeberfallDefinitiveEdition) (or WeeberfallSFW), including the mandatory `weeberfall.dfmod`.
- Optional but recommended: [Dynamic Portraits](https://github.com/MasterRoshiHehe/DynamicPortraits) and [Conversation Mode](https://github.com/MasterRoshiHehe/DFU-Conversation-Mode).

## Install (without Mod Organizer 2)

1. Install Daggerfall Unity 1.1.1 and the NPC Flat Replacer mod.
2. Download this repository (Code > Download ZIP, or a release) and unzip it.
3. Copy the `FlatReplacements` folder into `DaggerfallUnity_Data/StreamingAssets/` (merge with an existing `FlatReplacements` folder).
4. Copy the `ConversationMode` folder into `DaggerfallUnity_Data/StreamingAssets/` as well.
5. Copy the Weeberfall .dfmod files (and `weeberfall.dfmod`) into `DaggerfallUnity_Data/StreamingAssets/Mods/` and enable them in the DFU mod list.

## Install (Mod Organizer 2)

1. Create an empty mod in MO2 (right-click the mod list > Create empty mod > for example "Weeberfall NPCFR").
2. Open its folder and create `DaggerfallUnity_Data/StreamingAssets/` inside it.
3. Put the `FlatReplacements` and `ConversationMode` folders from this repository inside that `StreamingAssets` folder, so the paths are `.../StreamingAssets/FlatReplacements/*.json` and `.../StreamingAssets/ConversationMode/*.json`.
4. Install the Weeberfall .dfmod files and `weeberfall.dfmod` as their own MO2 mods, with the .dfmod files under `DaggerfallUnity_Data/StreamingAssets/Mods/`.
5. Enable all of them. Keep this mod below the art mods in the left pane if another mod also ships NPCFR records, so these win.

## Updating

Replace the two folders with the new versions. Check the releases page for builds; pre-Nexus builds appear there first.

## Credits

Team Weeberfall. Discord: https://discord.gg/sjggDRc6fY
