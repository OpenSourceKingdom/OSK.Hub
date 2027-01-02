---
layout: default
section-id: petra-godot
page-id: Logging
---

# Logging: Godot

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Logging-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Logging/tree/main/src/OSK.Petra.Godot.Logging)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Logging-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Logging)

## Summary

The Godot integration for [Logging]({{ '/docs/systems/petra/logging.html' | relative_url }}) adds a log sink that prints to the Godot console, along with some extra configuration for it. Users will only need to add the services through one of the `AddGodotLogging` DI extensions.

The logger can be configured to set custom text colors or custom log formats, if defaults are not preferred. `GodotLoggingOptions` also includes the options of the core library, such as how many logs to retain.

### Example

```csharp
services.AddGodotLogging(options =>
{
    options.LogColorOverrides[LogLevel.Warning] = Colors.Orange;
    options.CustomRichTextFormatter = (entry, color) => $"[color={color.ToHtml()}]{entry.Category}: {entry.Message}[/color]";
});
```
