---
layout: default
section-id: petra
page-id: Logging
---

# Logging

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Petra_Logging-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Logging)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Petra_Logging-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Logging)

## Summary

Logging is a useful tool to provide diagnostic and other information for an application and game engines are no different. In order to utilize standard .NET logging, Petra injects a logger provider that allows for consumers to add in separate `ILogSink` to record a log message. It also provides access to a log collector that can be configured for retaining logs to a certain limit, which can be accessed through dependency injection - `ILogCollector`. This can be useful in scenarios where a game might want event or similar logs to be displayable during runtime.

### Example

```csharp
services.AddLogging(logging => logging.AddPetraLogging(options =>
{
    options.MaxLogRetentionCapacity = 500;               // The collector keeps no logs unless this is set
    options.LogRetentionPeriod = TimeSpan.FromMinutes(10);
}));

// Every registered sink receives each log entry
services.AddSingleton<ILogSink, FileLogSink>();

public class FileLogSink : ILogSink
{
    public void Log(LogEntry entry)
    {
        File.AppendAllText("game.log", $"[{entry.TimeStamp:T}] {entry.LogLevel} {entry.Category}: {entry.Message}{Environment.NewLine}");
    }
}

// Later, e.g. for an in-game console
var page = logCollector.GetLogEntries(skip: 0, take: 50);
foreach (var entry in page.Data)
{
    console.AddLine(entry.Message);
}
```

See the [Logging documentation](https://opensourcekingdom.github.io/OSK.Petra.Logging/docs/overview.html) for choosing what is logged, custom log sinks, showing logs in the game, and the API reference.

## Engine Support

- [Godot]({{ '/docs/systems/petra/godot/logging.html' | relative_url }}): Logs to the Godot console, with custom colors and formats
