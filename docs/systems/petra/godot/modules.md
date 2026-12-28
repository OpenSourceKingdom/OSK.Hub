---
layout: default
section-id: petra-godot
page-id: Modules
---

# Modules: Godot

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Modules-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Godot.Modules)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Modules-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Modules) [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Module_Services-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Modules.Services)

## Summary

The Godot integration for [Modules]({{ '/docs/systems/petra/modules.html' | relative_url }}) represents a module as the root node of a scene, and is how most Petra services are set up in Godot. There may be parent or sibling modules, but a module is typically its own isolated unit of services and related entities.

The following are key components to the integration library:
- `GameModule`: A base node for an `IModule`
- `GameServiceModule`: A base node for an `IServiceModule`. When it is initialized, it fills the `[Inject]` properties of itself and every node below it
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

    public override void _Ready()
    {
        GameModuleBootstrapper.Initialize(this);
    }
}
```

Godot calls `_Ready` on child nodes before their parent, so in this example injected properties are not available yet in the `_Ready` of the nodes below the module.

To reuse the services of another module, such as a global one, set it as the parent:

```csharp
GameModuleBootstrapper.Initialize(this, options => options.WithParent(globalModule));
```
