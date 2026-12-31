# Forged iron: notes for AI agents

A dark, forged iron material with light rust. There are no models here. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | Textures |
|---|---|
| `Forged iron.blend` | 8K |
| `Forged iron - 4K.blend` | 4K |
| `Forged iron - 1K.blend` | 1K |
| `maps/` | The images. Every `.blend` finds them by relative path, so keep the folder beside the files |
| `asset.json` | The version, and where the textures came from. It needs no other repositories. [Format](https://github.com/StoryUniverseStudio/asset-format) |

Material names are the same in all three files, so one can be swapped for another.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Forged iron.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['Forged iron']
material = dst.materials[0]
```

Link rather than append where you can. The 8K images are large, and linking avoids copies.

## What to rely on

- **UVs:** the material reads a UV map called `UVMap`, where 1 unit is 1 metre. 
- **Optional point attributes, 0 to 1:** `wear`, `cavity` and `grime`. A model without them looks clean, not broken.
- **Nail rust** is a geometry nodes group in the same files. It writes a ring of `grime` around nails, and needs the collection that holds them.
- **The scale is a choice.** The texture's maker doesn't give a real-world size, so the 34 cm repeat was set by eye.

## Change it

- There's no build script. Edit the material in Blender, and make the same change in all three files.
- Test on a model with real-world UVs, such as [Metal strap](https://github.com/StoryUniverseStudio/metal-strap), close up and from a few metres away.
- Keep the material names the same, because other scenes link to them by name.
- The 8K images are the maker's originals. Adjust colours in the material, not in the images.
