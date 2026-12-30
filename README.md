# Wall plate

One adjustable wall plate for Blender, with two American sockets or a light switch.

![A white socket plate and a white switch plate](images/preview.jpg)

- **Two kinds:** a pair of sockets, or a switch that flips
- **Modelled, not painted on:** slots, earth holes and screws
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Wall plate.blend`, or append the **Wall plate** object to your scene. Select it and change the settings in its **Wall plate** modifier.
2. **For a ready-made one,** append it from the Hero, Standard or Background file.
3. Replace the placeholder materials: All four go with [Plastic](https://github.com/StoryUniverseStudio/plastic).

It stands upright. The origin is in the middle of its back. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Type | Two sockets, or a switch |
| Width | Side to side |
| Height | The height |
| Thickness | The thickness |
| On | Flips the switch up |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Plate, Inside, Slots, Screw | The materials |
| Detail | Hero, Standard or Background |

## Ready-made

| Object | Size | What it is |
|---|---|---|
| Socket plate | 70 mm × 7 mm × 115 mm | Two sockets |
| Switch plate | 70 mm × 18 mm × 115 mm | One switch |

Sizes are X × Y × Z.

Names, sizes and origins match in every file, so you can swap one level for another.

## Where the design comes from

The outside is 2¾ × 4½ inches, the common American size. The details are estimates. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Rebuilding it

From this folder, run:

```
blender -b --factory-startup --python-exit-code 1 -P source/build.py
```

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Plastic](https://github.com/StoryUniverseStudio/plastic).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
