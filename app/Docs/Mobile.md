# Mobile import guide

## Characters

Use the two rigged FBXs in each Low-Poly folder with the neighboring textures directory. Each Original folder contains a full Blender scene, an FBX and the full textures. Accessories are separate prop exports. Keep their relative paths to the original textures intact.

| Character | Full triangles | LOD0 | LOD1 | Bones | Separate item |
| --- | ---: | ---: | ---: | ---: | --- |
| [Max](../Assests/Models/Characters/Max/Low-Poly) | 81,194 | 10,312 | 4,675 | 41 | Backpack |
| [Lilly](../Assests/Models/Characters/Lilly/Low-Poly) | 18,564 | 10,654 | 4,703 | 42 | Backpack |
| [Piggy](../Assests/Models/Characters/Piggy/Low-Poly) | 38,024 | 9,001 | 5,103 | 39 | Bat and buckles |
| [Farmer](../Assests/Models/Characters/Farmer/Low-Poly) | 14,274 | 10,274 | 4,706 | 41 | Hat |
| [Monster](../Assests/Models/Characters/Monster/Low-Poly) | 16,462 | 10,804 | 4,698 | 41 | Armor |
| [Piggy’s daughter](../Assests/Models/Characters/Piggy-Childs/Girl/Low-Poly) | 17,430 | 10,820 | 4,706 | 41 | Shoes |
| [Piggy’s son](../Assests/Models/Characters/Piggy-Childs/Boy/Low-Poly) | 16,094 | 10,820 | 4,706 | 41 | Shoes |

Counts include equipped items after FBX reimport in Blender 5.3.1. The seven character rigs use up to four bone influences per vertex. Lilly has a ponytail bone. Piggy retains two single-frame poses and a bat attached to his hand. The other six use rest poses. Supply movement clips separately.

For Unity, start with one skeleton per character and map both detail levels by bone name. Test the LOD1 switch around 15% of screen height, especially the hands and faces. Both levels share color textures. Enable mipmaps and use device-compatible compression. Exclude original sources and unused accessories from the runtime build.

## Environment

Open [Complete-Env.blend](../Assests/Models/Environment/Original/Complete-Env.blend) for the editable farm, lighting and cameras. The [full FBX](../Assests/Models/Environment/Original/Wicker_End_Assembly.fbx) contains 888,769 triangles in 2,584 meshes. The [mobile assembly](../Assests/Models/Environment/Low-Poly/Farmhouse_Mobile.fbx) contains 203,766 triangles in 528 meshes. Each includes 11 rigged occupants. The two children seated in the cell are simplified models for the environment. For close shots, replace them with the individual rigs above and pose them for the scene.

Use the assembly for placement. For streaming, copy each numbered root transform to the corresponding [mobile module](../Assests/Models/Environment/Low-Poly/Separate%20Rooms). The [placement table](RoomPlacement.csv) gives Blender coordinates in metres with Z up and the build sheet number for each module. Apply the same axis conversion used for the FBX when importing the table. Remove the assembly when using the separate rooms. The [126 prop files](../Assests/Models/Environment/Accessories) include replacements for props already in the rooms and reference the Original/Textures directory.

| Build sheet | Modules | Location |
| --- | --- | --- |
| 1–2 | 14–19 and 01 | Yard, gate, barn, veranda and front door |
| 3–9 | 01–09 and 13 | Ground floor and roof |
| 10–12 | 20–23 | Store passage and Max’s three hiding rooms |
| 13–14 | 10–12 | Stairs, cellar passage and cages |
| 15–17 | 24–26 | Silent route, forbidden corridor and lab door |
| 18–23 | 27–32 | Lab entrance, prisoners, chemicals, children, Farmer and central hall |
| 24–28 | 33–37 | Hook, chain and switch vaults, Farmer’s cage and exit |
| Ducts 1–2 | 38–39 | Cellar and laboratory ducts |

In the assembled FBX, the two child armatures are top-level objects to preserve skinning. In the editable scene and module 30 they belong to the room. Use the module for streaming. Preserve door, gate, grille and wind wheel pivots when creating prefabs.

Limit active geometry to visible rooms. The mobile yard and orchard together account for 45,353 triangles. Use simple colliders and bake static lighting. Blender reimport checks cover texture paths, weights, module locations and triangle totals. Gameplay triggers, AI, animation playback in Unity, draw calls, memory and frame times on phones require separate game-side work.
