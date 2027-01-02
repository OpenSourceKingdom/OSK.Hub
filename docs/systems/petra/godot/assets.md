---
layout: default
section-id: petra-godot
page-id: Assets
---

# Assets: Godot

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Assets-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Assets/tree/main/src/OSK.Petra.Godot.Assets)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Assets-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Assets)

## Summary

The Godot integration for [Assets]({{ '/docs/systems/petra/assets.html' | relative_url }}) provides an `AssetManager` and numerous configuration data objects to add various asset packages, collections, modules, and entities using the editor.

The following are key components to the integration library:
- `AssetManager`: A node that implements the `IAssetManager` the asset system requires. It is configured with an `AssetManagerConfiguration` resource
- `GameAssetPackage`: An entire package of assets that can be used within the game application. An asset package can be pulled in via the standard asset configuration (e.g. base game assets) or via asset manager discovery of assets pulled in via DLC, In-App purchasing, or other means. Each package will define the collections it possesses as well as the assets that belong to those collections
- `EntityAssetCollection` and `ModuleAssetCollection`: Group related entities or modules
- `Node2DAssetDescriptor<TNode>` and `Node3DAssetDescriptor<TNode>`: Base resources to describe your own 2D and 3D entities
- `ModuleAssetDescriptor`: Describes a module, such as a level
- `AssetScene2DReference`, `AssetScene3DReference`, `AssetPath2DReference`, and `AssetPath3DReference`: Refer to an asset by its scene or by its path
- `SimpleLoadScreen`: A basic load screen with a background image, description, and progress bar, which is shown when a module is replaced. It can also wait for any user input before showing the module

Use `AddGodotAssets` to add the asset system to the DI container, and register your `AssetManager` node as the `IAssetManager`. Initialize the module in `_EnterTree`, as the node already needs its services when it enters the scene tree. Modules are loaded in several steps using [Workflows]({{ '/docs/systems/highlights/workflows.html' | relative_url }}), which `AddGodotAssets` also registers.
