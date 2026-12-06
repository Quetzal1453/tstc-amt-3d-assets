# TSTC AMT 3D Asset Library

Free 3D models, materials and lighting files for TSTC Aviation Maintenance three.js lessons and CBTs.

Status: release 1, pinned commit 8318b2c9800896358f7b524cc96f1e72673fade8 (Dec 6, 2026): 21 models and 33 material sets (512 px), all CC0. HDRI lighting files are not hosted yet. Full list in ASSET_MANIFEST.md.

## What goes here
- CC0 assets (no approval needed) and CC-BY 4.0 assets the program lead has approved, with a credit line in CREDITS.md.
- Every file under 20 MB (jsDelivr limit). Phone-friendly target is under 5 MB per model.
- No NC, ND, SA, GPL, editorial-only or store-license assets.

## Folders
- models/ GLB files
- hdri/ 1K .hdr lighting files (not uploaded yet)
- materials/<name>/512/ PBR texture sets (color, normal, roughness, metalness, ao)

## How a lesson loads a file
Use jsDelivr pinned to a commit (or a tag, if one is added later), for example:
https://cdn.jsdelivr.net/gh/Quetzal1453/tstc-amt-3d-assets@8318b2c9800896358f7b524cc96f1e72673fade8/models/ph_hand_truck_1k.glb
Every change gets a new pinned address. Never point a lesson at a branch. Backup address with the same pin: https://raw.githubusercontent.com/Quetzal1453/tstc-amt-3d-assets/8318b2c9800896358f7b524cc96f1e72673fade8/PATH

## How a bot finds files
Bots read ASSET_MANIFEST.md (plain tables, no code blocks) at:
https://raw.githubusercontent.com/Quetzal1453/tstc-amt-3d-assets/main/ASSET_MANIFEST.md

## License
Each asset keeps its own license, listed in ASSET_MANIFEST.md and CREDITS.md. Any code in this repo is MIT.
