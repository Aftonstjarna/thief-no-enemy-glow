# No Enemy Dark Glow (`ae_neg.kpf`)

**Author:** Aftonstjarna

Removes the faint, unshaded dark-room rim glow ("enemy glow") added by the
Remastered Graphics pack so enemies and objects stay naturally dark in
pitch-black shadows.

## Screenshots

| Before (Remastered Graphics) | After (No Enemy Dark Glow) |
| --- | --- |
| ![Before — unshaded dark-room rim glow](images/before.jpg) | ![After — rim glow removed](images/after.jpg) |

**Worst-case example of the vanilla dark-room glow:**

![Worst-case vanilla enemy dark-room glow](images/glow-worst-case.jpg)

## Installation

1. Open your *Thief: The Dark Project Remastered* install folder (`$GAME_DIR`)
   (In Steam: right-click the game → **Manage** → **Browse local files**).
2. Extract `ae_neg-<version>.zip` directly into `$GAME_DIR/` so
   `mods/ae_neg.kpf` goes into `$GAME_DIR/mods/`.
3. Launch the game, open **Extras** → **Mods**, enable **No Enemy Dark Glow**
   (loaded above **Remastered Graphics** if load order matters), and click
   **Apply**.

### Alternative: Extract `res/` zip (avoids load-order issues)

The game's default `uber_mod_path` (`./res+kpf:/ubermod`) loads
`$GAME_DIR/res/` at highest priority (above **Remastered Graphics**, Fan
Missions, and `mods/`), avoiding **Remastered Graphics** occasionally sorting
above the mod in load order, with no `cam_mod.ini` edits or `-local` launch flag
required:

1. Download `ae_neg-<version>-res.zip` and extract it directly into `$GAME_DIR/`
   so `res/materials/` (`ND-IR_rim.png`, `ae_neg_liq_ir.png`) and
   `res/obj/txt16/` (`ND-warrorliq.mtl`, `ND-garrowliq.mtl`) merge into
   `$GAME_DIR/res/`.
2. Make sure `ae_neg.kpf` is not also enabled in **Extras** → **Mods**
   (remove it from `$GAME_DIR/mods/` if previously copied there).
3. To uninstall or disable later, delete those extracted files under
   `$GAME_DIR/res/materials/` and `$GAME_DIR/res/obj/txt16/`.

## What It Changes

- Overrides `materials/ND-IR_rim.png` from the Remastered Graphics pack with
  solid black (`#000000`), removing the unshaded rim highlight without affecting
  normal in-game lighting.
- Redirects `obj/txt16/ND-warrorliq.mtl` (Water Arrow) and
  `obj/txt16/ND-garrowliq.mtl` (Gas Arrow) from `materials/ND-IR_rim.png` to a
  dedicated grazing-angle incidence ramp (`materials/ae_neg_liq_ir.png`) so
  their `INV_SRC_ALPHA` crystal translucency is preserved.

## Changelog

### v1.1.0
- Preserved Water Arrow (`ND-warrorliq.mtl`) and Gas Arrow (`ND-garrowliq.mtl`) crystal translucency by redirecting them to a dedicated grazing-angle incidence ramp (`materials/ae_neg_liq_ir.png`).
- Shortened the archive filename to `ae_neg.kpf` and packaged releases as root-extract `ae_neg-1.1.0.zip` alongside the alternate loose-file `ae_neg-1.1.0-res.zip`.

### v1.0
- Initial release: removes the unshaded dark-room rim glow added by the
  Remastered Graphics pack.

## AI Notice

This mod and its documentation were created with AI assistance.
