---
layout: default
section-id: petra
page-id: primitives
---

# Primitives

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Primitives-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Godot.Primitives)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Primitives-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Primitives)

## Summary

Primitives is not currently an agnostic library, but an engine specific integration for the Petra framework. This is meant to mainly aid in configuration or similar needs when .NET standard data structures can not be inherently utilized in various game editors.

### Godot Integration

The Godot integraion provides a way to create Timespans, automatic Guid identifiers, and various nullable style data types.

#### Example

```csharp
public partial class Spawner : Node
{
    [Export] public GuidIdentifier SpawnerId { get; set; }    // Generated once in the editor, then kept
    [Export] public TimeSpanResource Cooldown { get; set; }
    [Export] public MinMaxFloat SpawnRadius { get; set; }
    [Export] public NullableFloat SpeedOverride { get; set; } // Unset unless enabled in the inspector

    public override void _Ready()
    {
        Guid id = SpawnerId;
        TimeSpan cooldown = Cooldown;
        float? speedOverride = SpeedOverride;
        var radius = GD.RandRange(SpawnRadius.Min, SpawnRadius.Max);
    }
}
```