# No Enemy Dark Glow (`no_enemy_glow.kpf`)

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

1. Open your *Thief: The Dark Project Remastered* install folder
   (In Steam: right-click the game → **Manage** → **Browse local files**).
2. Copy `no_enemy_glow.kpf` into the `mods/` folder.
3. Launch the game, open **Extras** → **Mods**, enable **No Enemy Dark Glow**
   (loaded above **Remastered Graphics** if load order matters), and click
   **Apply**.

## What It Changes

Overrides `materials/ND-IR_rim.png` from the Remastered Graphics pack with
solid black (`#000000`), removing the unshaded rim highlight without affecting
normal in-game lighting.

## Changelog

### v1.0
- Initial release: removes the unshaded dark-room rim glow added by the
  Remastered Graphics pack.

## AI Notice

This mod and its documentation were created with AI assistance.
