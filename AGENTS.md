# Webcam: notes for AI agents

One adjustable webcam for Blender: a ball on a small stand, like those of about 2005. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Webcam.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Webcam.blend", link=False) as (src, dst):
    dst.objects = ["Webcam"]
webcam = dst.objects[0]
bpy.context.scene.collection.objects.link(webcam)

modifier = webcam.modifiers["Webcam"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Tilt"]).value = 0.4
getattr(modifier.properties.inputs, ids["Cable"]).value = 0.5
webcam.update_tag()
```

## What to rely on

- **Origin:** under the middle of the stand. The lens faces -Y, and the cable leaves towards +Y.
- **Material slots:** `Body`, `Ring`, `Lens`, `Stand`, `Cable colour`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **The cable just ends.** Hide its end behind something.

## Change it

The script is `webcam/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render it from the front, tilted up and turned, at all three detail levels.
