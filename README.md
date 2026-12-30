# 🐷 The Piggy

## 🎮 About the Game

**The Piggy** is a 5-chapter stealth, survival, and puzzle game. Players navigate through approximately **30 distinct areas**—ranging from a muddy farmyard and creaking farmhouse to a secret basement, hidden rooms, and an underground laboratory.

Using sound-based stealth, hiding spots, distractions, and clever traps, your mission is to uncover the truth behind the strange experiments, rescue **Max**, find the antidote, and escape alive.


## Mobile game assets

Use the Low-Poly folders for [Piggy](app/Assets/Characters/Piggy/Low-Poly), [Farmer](app/Assets/Characters/Farmer/Low-Poly), [both children](app/Assets/Characters/Piggy-Childs) and the [farmhouse](app/Assets/Environment/Complete%20Environment/Low-Poly). [Max](app/Assets/Characters/Max/Mobile) and [Bram](app/Assets/Characters/Bram/Mobile) use Mobile folders. The [mobile import guide](app/Docs/Mobile.md) lists triangle counts, animation clips, texture sizes and placement instructions.

## Art assets

Start with [Complete-Env.blend](app/Assets/Environment/Complete%20Environment/Original/Complete-Env.blend) for the editable environment and lighting. The [assembled FBX](app/Assets/Environment/Complete%20Environment/Original/Wicker_End_Assembly.fbx) shows how the separate roots fit together.

| Folder | Contents |
| --- | --- |
| [Characters](app/Assets/Characters) | Each character has an editable Blender file, rigged FBXs and external textures. Accessories are also available separately. |
| [Farmhouse](app/Assets/Environment/Complete%20Environment) | Current environment, 39 separate [modules](app/Assets/Environment/Complete%20Environment/Original/Separate%20Rooms) and 126 [reusable props](app/Assets/Environment/Complete%20Environment/Accessories) with shared textures. |
| [Abandoned House](app/Assets/Environment/Abandoned-House) | Earlier environment used by the [farm scene with Piggy](app/Assets/Scenes/Farm-With-Piggy). |
| [Archive](app/Archive) | Bram, Blackthorn and the earlier Piggy source package. |
| [Docs](app/Docs) | Room lists and environment planning. |

Keep each textures folder beside its source. The farmhouse uses metres. The numbered FBXs use local origins, so copy placement from the matching assembly root before replacing a room. Import the assembly or the individual modules to avoid overlapping geometry. The Blender scene holds the lighting setup. In Unity, check normal-map import settings and transparent materials before saving prefabs.

Keep turnarounds in a local Ref folder and review renders in Views. Neither belongs in the game assets.
