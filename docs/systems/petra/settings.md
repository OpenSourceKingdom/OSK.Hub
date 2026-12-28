---
layout: default
section-id: petra
page-id: Settings
---

# Settings

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Petra_Settings-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Settings)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Petra_Settings-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Settings)

## Summary

Settings is a system for storing, retrieving, validating, and applying game settings, such as graphics options, volume, or starting gold. Settings are described with a plain class, and the library handles defaults, validation, undo, and when to load, save, and apply them. It also describes each setting well enough for an engine integration to build a settings screen from it.

Every public property with a public getter and setter is a setting, and a property with another settings class as its type is a group of settings. Attributes are optional, and add names, descriptions, defaults, and validation.

The key components are:
- `ISettingsService`: The entry point. It loads a settings class and opens a workspace for it
- `ISettingsWorkspace`: Where settings are changed, then applied or undone together. A settings screen would typically open one
- `ISettingsProvider`: Gives the current settings to code that only needs to read them, without a workspace
- `ISettingsAdapter`: Implemented by the application to load, save, and apply a settings class. Each class has its own, so player settings and the settings of a saved game can be stored in different places. Without one, settings are only kept in memory
- `ISettingChoiceProvider`: Provides choices that are only known while the game runs, such as the resolutions a screen supports

### Example

```csharp
public class MyGameSettings
{
    public bool VSync { get; set; } = true;

    [NumericSetting<int>(Default = 500, Min = 0, Max = 10000)]
    public int StartingGold { get; set; }

    [SingleChoiceSetting<int>]
    [Choice<int>(Name = "30 FPS", Value = 30)]
    [Choice<int>(Name = "60 FPS", Value = 60, IsDefault = true)]
    public int FrameLimit { get; set; }

    [SettingGroup(Name = "Sound")]
    public AudioSettings Audio { get; set; } = new();
}

public class AudioSettings
{
    [NumericSetting<float>(Name = "Volume", Default = 0.5f, Min = 0, Max = 1)]
    public float MasterVolume { get; set; }
}

// IGameAudio is your own service
public class MyGameSettingsAdapter(IGameAudio audio) : ISettingsAdapter<MyGameSettings>
{
    private const string FilePath = "settings.json";

    public async Task<Output<MyGameSettings>> LoadAsync(CancellationToken cancellationToken = default)
    {
        if (!File.Exists(FilePath))
        {
            return Out.DataNotFound<MyGameSettings>(); // Nothing saved yet, so the defaults are used
        }

        var json = await File.ReadAllTextAsync(FilePath, cancellationToken);
        return Out.Success(JsonSerializer.Deserialize<MyGameSettings>(json)!);
    }

    public async Task<Output<MyGameSettings>> SaveAsync(MyGameSettings settings, CancellationToken cancellationToken = default)
    {
        await File.WriteAllTextAsync(FilePath, JsonSerializer.Serialize(settings), cancellationToken);
        return Out.Success(settings);
    }

    // Called when a workspace is opened, and after changes are saved
    public void Apply(MyGameSettings settings) => audio.SetVolume(settings.Audio.MasterVolume);
}

services.AddGameSettings();
services.AddSettings<MyGameSettings, MyGameSettingsAdapter>();

var settingsService = serviceProvider.GetRequiredService<ISettingsService>();
var output = await settingsService.OpenWorkspaceAsync<MyGameSettings>();
if (output.IsSuccessful)
{
    var workspace = output.Data;

    var changes = workspace.Context.GetSettings();
    changes.Audio.MasterVolume = 0.8f;
    workspace.Context.ApplySettings(changes); // Validates the values, but doesn't save them yet

    await workspace.ApplySettingsAsync(); // Or workspace.UndoSettingChanges() to go back
}

// Anywhere else in the game
var settingsProvider = serviceProvider.GetRequiredService<ISettingsProvider<MyGameSettings>>();
var startingGold = settingsProvider.GetCurrent().StartingGold;
```

See the [Settings documentation](https://opensourcekingdom.github.io/OSK.Petra.Settings/docs/overview.html) for runtime choices, validation rules, supported types, and the API reference.

## Engine Support

- [Godot]({{ '/docs/systems/petra/godot/settings.html' | relative_url }}): UI components that show settings to players, such as toggles, sliders, and dropdowns
