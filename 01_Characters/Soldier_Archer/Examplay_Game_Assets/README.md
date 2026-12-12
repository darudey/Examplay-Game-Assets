# Examplay Game Assets — Delivery Package

This package is organized by character and asset type. It currently contains the curated Archer soldier set only. Other character assets should be added after their source images are inventoried and approved; they are not silently mixed into this delivery.

## Folder convention

- `01_Enemy_Soldiers/Archer/sprites/` — individual game-ready pose PNGs.
- `01_Enemy_Soldiers/Archer/previews/` — visual contact sheet for quick review.
- `01_Enemy_Soldiers/Archer/tools/` — standalone browser preview/test page.

## Archer assets

Six individual PNG files, each 512 × 512 pixels, RGBA (alpha transparency):

1. `soldier_archer_idle_01.png`
2. `soldier_archer_idle_02.png`
3. `soldier_archer_draw_01.png`
4. `soldier_archer_release_01.png`
5. `soldier_archer_hit_01.png`
6. `soldier_archer_fall_01.png`

## Use

Use the PNGs as individual static pose assets. The HTML file is a preview/mock battlefield test, not integration into the production game. Confirm actual in-game scale, anchor/foot alignment, animation timing, and hit/fall transitions in the target game engine before treating the set as production-final.
