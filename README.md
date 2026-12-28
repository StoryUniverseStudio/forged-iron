# Forged iron

A dark, blacksmith-forged iron material with light rust, for Blender and Cycles.

![Forged iron](images/preview.jpg)

## What's inside

- **Forged iron:** the material
- **Nail rust:** a geometry nodes effect that adds a thin rusty ring where nails or rivets meet the iron

## How to use it

1. Link or append **Forged iron** from `Forged iron.blend`, and keep the `maps` folder beside the file.
2. Give your mesh a UV map called `UVMap`, scaled so that 1 UV unit is 1 metre. The texture repeats every 34 cm. The maker doesn't give a real-world size, so that was chosen by eye.
3. For worn, brighter edges, add a point attribute called `wear`, from 0 to 1.
4. For rust around nails, add a Geometry Nodes modifier with **Nail rust** and choose the collection that holds the nails.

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
