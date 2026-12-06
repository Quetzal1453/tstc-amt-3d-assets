# TSTC AMT 3D Asset Library

Free 3D models, materials and lighting files for TSTC Aviation Maintenance three.js lessons and CBTs.

Status: created Dec 6, 2026 with Carlos's approval. No asset files uploaded yet; see ASSET_MANIFEST.md.

## What goes here
- CC0 assets (no approval needed) and CC-BY 4.0 assets the program lead has approved, with a credit line in CREDITS.md.
- Every file under 20 MB (jsDelivr limit). Phone-friendly target is under 5 MB per model.
- No NC, ND, SA, GPL, editorial-only or store-license assets.

## Folders
- models/ GLB files
- hdri/ 1K .hdr lighting files
- materials/<name>/ PBR texture sets (color, normal, roughness, metalness, ao)

## How a lesson loads a file
Use jsDelivr with a fixed tag, for example:
https://cdn.jsdelivr.net/gh/Quetzal1453/tstc-amt-3d-assets@v1.0.0/models/hand_truck.glb
Make a new tag for every change. Never point a lesson at a branch.

## How a bot finds files
Bots read ASSET_MANIFEST.md (plain tables, no code blocks) at:
https://raw.githubusercontent.com/Quetzal1453/tstc-amt-3d-assets/main/ASSET_MANIFEST.md

## License
Each asset keeps its own license, listed in ASSET_MANIFEST.md and CREDITS.md. Any code in this repo is MIT.
