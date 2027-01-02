---
layout: default
section-id: petra-godot
page-id: Modules
---

# Modules: Godot

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Modules-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Modules/tree/main/src/OSK.Petra.Godot.Modules) [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Module_Services-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Modules/tree/main/src/OSK.Petra.Godot.Modules.Services)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Modules-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Modules) [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Module_Services-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Modules.Services)

## Summary

The Godot integration for [Modules]({{ '/docs/systems/petra/modules.html' | relative_url }}) represents a module as the root node of a scene, and is how most Petra services are set up in Godot. There may be parent or sibling modules, but a module is typically its own isolated unit of services and related entities.

The following are key components to the integration library:
- `GameModule`: A base node for an `IModule`
- `GameServiceModule`: A base node for an `IServiceModule`. When it is initialized, it fills the `[Inject]` properties and fields of itself and every node below it
- `GameModuleBootstrapper`: Builds the services for an `IServiceModule` and initializes it
- `IGameServiceConfigurator`: Registers services for a module. It can be implemented by the module itself, or passed to the bootstrapper to share it between modules

### Example

```csharp
public partial class LevelModule : GameServiceModule, IGameServiceConfigurator
{
    public override ModuleName ModuleName => "Level01";

    public void Configure(IGameModuleServiceBuilder serviceBuilder)
    {
        serviceBuilder.Services.AddGodotLogging();
        serviceBuilder.AddNode<EnemySpawner>(); // A node that is already in the scene
    }

    public override void _EnterTree()
    {
        GameModuleBootstrapper.Initialize(this);
    }
}
```

Initialize the module in `_EnterTree`, so the nodes below it can use their services in `_Ready`. Godot calls `_Ready` on child nodes before their parent, so initializing in the module's `_Ready` is too late for them.

To reuse the services of another module, such as a global one, set it as the parent:

```csharp
GameModuleBootstrapper.Initialize(this, options => options.WithParent(globalModule));
```

The module's own services are used first, and the parent's for anything it does not have. Initialize the parent first, as its services are read when the module is initialized.
