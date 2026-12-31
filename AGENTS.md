# Wall plate: notes for AI agents

One adjustable wall plate for Blender, with two American sockets or a light switch. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Wall plate.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Wall plate.blend", link=False) as (src, dst):
    dst.objects = ["Wall plate"]
plate = dst.objects[0]
bpy.context.scene.collection.objects.link(plate)

modifier = plate.modifiers["Wall plate"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Type"]).value = 'Switch'
getattr(modifier.properties.inputs, ids["On"]).value = True
plate.update_tag()
```

## What to rely on

- **Origin:** the middle of the back, which goes against the wall. The front faces -Y.
- **Types:** `Sockets`, `Switch`.
- **Material slots:** `Plate`, `Inside`, `Slots`, `Screw`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **It isn't wired to anything.** On only moves the switch.

## Change it

The script is `wall-plate/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render both kinds close up, with the switch on and off, at all three detail levels.
