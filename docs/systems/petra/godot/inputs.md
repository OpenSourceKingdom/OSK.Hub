---
layout: default
section-id: petra-godot
page-id: Inputs
---

# Inputs: Godot

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Inputs-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Inputs/tree/main/src/OSK.Petra.Godot.Inputs)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Inputs-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Inputs)

## Summary

The Godot integration for [Inputs]({{ '/docs/systems/petra/inputs.html' | relative_url }}) is handled utilizing an input manager and configuring an input manager configuration in the Godot editor. Most of the core input manager logic is set within a base class that can be extended by different applications if the implementation provided is insufficient for some reason.

The following are key components to the integration library:
- `InputEventManager`: An input manager node that sends Godot's input events to the input system. Inherit from `InputManager` to create your own
- `InputManagerConfiguration`: The resource that the input system's configuration is created from
- `ActionDefinitionResource`: Configures an action definition
- `InputSchemeResource` and `DeviceMapResource`: Configure an input scheme, and the inputs it uses on each device
- `SimpleInputResource`, `CombinationInputResource`, and `PointerInputResource`: Map a single input, a combination of inputs, or a pointer to an action

There are also extensions for `IInputEventContext` that help with pointers, such as `GetGameObjects` to find the 2D or 3D nodes under one.

## Setup

To fully utilize this library in a godot scene:
- Use a DI container and add required services using `AddLogging` and `AddGodotInputSystem`, along with the classes that contain your actions (see [Modules]({{ '/docs/systems/petra/godot/modules.html' | relative_url }}) to utilize a .NET native DI container for Godot)
- Initialize the module in `_EnterTree`, as the input manager already needs its services when it enters the scene tree
- Add an input manager to the scene (see `InputEventManager` for one such implementation)
- Configure the input system for your scene's needs (local players, join behavior, action definitions, etc.)
- Enjoy a .NET DI based input system within Godot!
