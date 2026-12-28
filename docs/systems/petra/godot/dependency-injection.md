---
layout: default
section-id: petra-godot
page-id: dependency-injection
---

# Dependency Injection: Godot

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Extensions-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Extensions.Petra.Godot/tree/main/src/OSK.Extensions.Petra.Godot.DependencyInjection)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Extensions-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Extensions.Petra.Godot.DependencyInjection)

## Summary

The Godot extensions for [Dependency Injection]({{ '/docs/systems/petra/dependency-injection.html' | relative_url }}) add nodes that are already in a scene to a DI container, so other game entities can use them as services.

`AddSingletonNode` registers a node by its own type, or by an interface it implements. You can pass the node itself, or a root node to search from. Searching throws an error if the scene has no node of that type.

### Example

```csharp
// Finds the node somewhere below the root node
services.AddSingletonNode<EnemySpawner>(sceneRoot);

// Registers it by its interface instead
services.AddSingletonNode<IEnemySpawner, EnemySpawner>(sceneRoot);
```

To set up a container for a whole scene, and have the `[Inject]` properties of its nodes filled in, see [Modules]({{ '/docs/systems/petra/godot/modules.html' | relative_url }}).
