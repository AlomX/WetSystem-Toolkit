# Wet System Modder Toolkit

Make your own buildable objects for Subnautica 2 with a small JSON file. No UE4SS, no Lua, no Blueprint work.

The game mod itself, **Wet System**, is a separate download. Players need it to use your pack. This toolkit is only for authors.

## What you need
- The Subnautica 2 modkit project and its custom Unreal Engine 5.7 build (set up as in the modkit's own instructions).
- The toolkit zip from the Releases page of this repository.
- Your meshes and textures, imported in the modkit project.

## Setup
1. Extract the toolkit zip.
2. Copy the folders inside `Plugins/` (`WetSystem`, `WetSystemEditor`) into `<modkit>/Plugins/`.
3. Put your `.wet.json` files in `WetSystemToolkit/packs/`. `wetposter.wet.json` is a working example.
4. Name your pack plugin starting with `Wet` (for example `WetMyPack`) and keep its assets in `Content/Mods/WetMyPack`.

## Generate
Run, with full paths:

```
UnrealEditor-Cmd.exe <modkit>\Subnautica2.uproject -run=pythonscript -script=<toolkit>\native\wet_generate.py -unattended -nullrhi
```

Check `native/wet_generate.log`. A good run ends with `N built, 0 failed`.

## Package
Package your plugin with Alpakit, then copy it to `<game>\Subnautica2\Mods\WetMyPack\` (the folder holding the `.uplugin` and `Content\Paks`).

## Example .wet.json
```json
{
  "id": "my_poster", "builderCategory": "Posters", "category": "Posters",
  "kind": "decoration",
  "name": "My Poster",
  "description": "A poster for your base.",
  "staticMesh": "/MyPack/Meshes/SM_MyPoster",
  "baseDA": "/Game/Data/BaseBuilding/BuilderActions/DA_Poster_KeepCalm_ConstructData.DA_Poster_KeepCalm_ConstructData",
  "recipe": { "ingredients": [ { "item": "DA_Titanium_ItemType", "count": 1 } ] },
  "placement": "WallOnly"
}
```

`placement` is a preset name, or an object like `{"preset": "WallOnly", "interactDistance": 200}`.
Presets: `Anywhere`, `FloorOnly`, `WallOnly`, `CeilingOnly`, `InteriorFloor`, `InteriorWall`, `InteriorCeiling`, `BaseAnywhere`, `Outside`.

## Good to know
- Test on a spare save. Back it up first.
- A game update can break packs.
- Third-party models and textures need a licence that lets you redistribute them.
- Multiplayer is untested.
