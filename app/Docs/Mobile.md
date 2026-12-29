# Mobile import guide

Copy the FBXs and the matching textures directory from each Mobile folder. Each character includes a Blender source and two rigged exports. LOD0 carries the close view. Switch to LOD1 at a distance. Use one skeleton and remap the second set of skinned renderers to the matching bones when setting up an LOD Group in Unity. When testing, start with LOD1 below 15% of screen height. Check the switch on the target device, especially the eyes, apron and hands.

| Character | LOD0 triangles | LOD1 triangles | Bones | Color maps | Motion |
| --- | ---: | ---: | ---: | --- | --- |
| [Max](../Assets/Characters/Max/Mobile) | 8,166 | 3,365 | 41 | 2 × 1024, 1 × 512 | A-pose, ready for animation |
| [Piggy](../Assets/Characters/Piggy/Mobile) | 8,253 | 4,091 | 39 | 3 × 1024, 1 × 512 | Two one-frame poses |
| [Bram](../Assets/Characters/Bram/Mobile) | 9,098 | 4,299 | 25 | 1 × 1024 | Forward and in-place walk cycles |

These are triangle counts after FBX reimport in Blender 5.3.1, including equipped items. Each mesh uses up to four bone influences per vertex. Both distances share the same color maps. Use a simple shader, mipmaps and texture compression supported by the phone. Keep the full-size sources outside the runtime build.

Max was modeled from the supplied three views. His backpack can be hidden independently. The full Max and Piggy models include normal maps in their own textures folders. The mobile versions use color maps only. Bram uses a baked color atlas from the archived [walk study](../Archive/Characters/Bram/Bram_Walk.blend). His rig is scaled to 35% of the study, about 1.93 m tall during the walk. Keep the imported scale. Find individual item exports in [Max’s accessories](../Assets/Characters/Max/Accessories), [Piggy’s accessories](../Assets/Characters/Piggy/Accessories) and [Bram’s accessories](../Assets/Characters/Bram/Mobile/Accessories).

## Farmhouse

The [mobile assembly](../Assets/Environment/Complete%20Environment/Mobile/Farmhouse_Mobile.fbx) contains 144,594 triangles in 427 meshes. The full assembly contains 829,343 triangles in 2,407 meshes. Static parts are grouped within each module. Hinges, gates and the wind wheel retain their pivots. The separate props are editable replacements for objects already included in the environment.

Use the assembly as the placement reference. For a streamed level, copy each numbered root transform to its corresponding [separate module](../Assets/Environment/Complete%20Environment/Mobile/Separate%20Rooms). Remove the reference assembly before playing. Limit active rooms to those visible or reachable through the next doorway. The farmyard and orchard together use 45,353 triangles, so exclude them when the cellar blocks the view. Use simple colliders and baked lighting where possible.

The exports were checked after moving the files and disabling automatic texture search. Rig deformation, texture links and module placement were checked in Blender. Unity setup, draw calls, memory and frame times still need testing in the game on a low-end phone.
