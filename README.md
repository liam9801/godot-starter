# godot-starter

Starter template for Godot 4.7 games, for desktop and for Xogot on iPad (Mobile renderer).
This template targets Godot 4.7.

## How to use this template

1. On GitHub, open this repository and click **Use this template** -> **Create a new repository**.
2. Give the new repository a name and create it.
3. Clone it, or download it, and open it in Godot or Xogot:
   - Desktop: in the Godot project manager, click **Import**, select `project.godot`, then open it.
   - Xogot (iPad): clone the repository in Xogot, or open the project folder in Xogot.
4. On the first open, Godot imports the addon files. When the import ends, the plugins are active.

The 3D physics engine is set to **Jolt Physics** (`physics/3d/physics_engine = "Jolt Physics"`).
Jolt is built into Godot 4.4 and later, so no addon is needed.

## What is enabled

| Item | Version | Source | How it is enabled |
| --- | --- | --- | --- |
| Jolt Physics | Built into Godot 4.7 | Godot engine | `[physics] 3d/physics_engine="Jolt Physics"` |
| Terrain3D | v1.1.0-stable | github.com/TokisanGames/Terrain3D | `addons/terrain_3d`, enabled in `[editor_plugins]` |
| Effekseer for Godot4 | 1.80.7 | github.com/effekseer/EffekseerForGodot4 | `addons/effekseer`, enabled in `[editor_plugins]` |
| Voxel Tools (GDExtension) | 1.7 (`v1.7x` release) | github.com/Zylann/godot_voxel | `addons/zylann.voxel`, loads as a GDExtension |

Notes:
- **Terrain3D** v1.1.0 supports Godot 4.5 to 4.8. The `demo/` folder from the release zip is not included.
- **Effekseer for Godot4** 1.80.7 needs Godot 4.6 or later. All platform binaries from the zip are included. No single file is over 90 MB, so no platform was dropped.
- **Voxel Tools** 1.7 GDExtension is made for Godot 4.5 and later. It is a GDExtension only: it has no `plugin.cfg` and no editor plugin to enable. The release notes say this GDExtension has not had much testing. The other option from that project is a custom Godot build with the voxel module built in.

## Tools that are not in this repo

These tools from the list are not included, for these reasons:

- **Recast Navigation**: already inside Godot. Use `NavigationRegion3D` and `NavigationAgent3D`.
- **FastNoiseLite**: already inside Godot. Use the `FastNoiseLite` resource.
- **meshoptimizer**: already inside Godot. Godot makes mesh LODs automatically.
- **Material Maker**: a separate desktop app for making textures: github.com/RodZill4/material-maker. It is not a Godot addon.
- **ozz-animation**: a C++ animation library for other engines. It has no Godot addon.
- **bgfx**: a C++ rendering library for other engines. It has no Godot addon.
