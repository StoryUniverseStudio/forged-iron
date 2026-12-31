# Forged iron

A dark, blacksmith-forged iron material with light rust, for Blender and Cycles.

![Forged iron on flat and bent straps](images/preview.jpg)

## Files

| File | Textures |
|---|---|
| `Forged iron.blend` | 8K, for close-ups |
| `Forged iron - 4K.blend` | 4K |
| `Forged iron - 1K.blend` | 1K, for backgrounds |

Each has the same material, **Forged iron**, and a geometry nodes effect, **Nail rust**, that adds a thin rusty ring where nails or rivets meet the iron. Keep the `maps` folder beside the files.

## How to use it

1. Link or append **Forged iron** from one of the files.
2. Give your model a UV map called `UVMap`, scaled so that 1 UV unit is 1 metre. The texture repeats every 34 cm, a size chosen by eye.
3. For rust around nails, add a Geometry Nodes modifier with **Nail rust** and choose the collection that holds the nails.

[Metal strap](https://github.com/StoryUniverseStudio/metal-strap) is an adjustable strap that already has everything set up.

### Optional: wear and dirt

If your model has these point attributes, from 0 to 1, the iron responds to them. Without them, you get clean iron.

| Attribute | Shows |
|---|---|
| `wear` | Brighter, rubbed edges |
| `cavity` | Dark rust pits |
| `grime` | Dirt, and the rust rings from Nail rust |

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and texture sources are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

The image files in `maps` are unchanged. Their colours are adjusted in the material.

All textures were made by [ambientCG](https://ambientcg.com/) and released under CC0. No credit is required, but they deserve it.

| Used for | Texture | Original | Also listed at | Download used |
|---|---|---|---|---|
| Iron | Metal 021 | [ambientCG](https://ambientcg.com/a/Metal021) | [CC0 Textures](https://cc0-textures.com/t/cc0t-metal-021) | [8K JPG](https://ambientcg.com/get?file=Metal021_8K-JPG.zip) |

See [ambientCG's licence page](https://docs.ambientcg.com/license/) for their terms.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, chose the textures, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.
- **What isn't from this process:** the texture images, which are ambientCG's work, as credited above.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

The 8K images are unchanged. The smaller sizes were made from them.

## Versions

- **1.1.4:** `asset.json` now lists every material and its settings. The materials are the same
- **1.1.3:** adds tags and a thumbnail to asset.json. The Blender files are the same
- **1.1.2:** adds asset.json, which lists the version and what this needs
- **1.1.1:** notes for AI agents
- **1.1.0:** 4K and 1K versions, and dark pits
- **1.0.0:** first version
