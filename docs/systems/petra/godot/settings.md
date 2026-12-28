---
layout: default
section-id: petra-godot
page-id: Settings
---

# Settings: Godot

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Settings-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Settings/tree/main/src/OSK.Petra.Godot.Settings)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Settings-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Settings)

## Summary

The Godot integration for [Settings]({{ '/docs/systems/petra/settings.html' | relative_url }}) provides UI components that show settings to players and let them change them. The components follow the values in the workspace, including when changes are undone or reset.

The key components are:
- `BooleanSettingComponent`: Shows an on/off setting as a button that switches between two textures
- `NumericSliderComponent`: Shows a number setting as a slider
- `SingleChoiceDropdownComponent`: Shows a setting with a list of choices as a dropdown
- `SettingComponent<TSetting, TValue>`: The base class for your own components
- `SettingComponentInformation`: A resource that lists which component scene to use for each type of setting, using a `SettingTypeComponentDescriptor` for each
- `SettingsComponentProvider`: A node that creates the components from that resource

## Setup

1. Create a scene for each type of setting you want to show, with one of the components as its root, and assign its controls in the inspector
2. Create a `SettingComponentInformation` resource, and add a `SettingTypeComponentDescriptor` for each scene. A descriptor can be limited to a single settings class or property by selecting its script. The first descriptor that matches is used, so put those at the top
3. Add a `SettingsComponentProvider` node to your scene, and assign the resource to it
4. Register the services, with the node as the `ISettingComponentProvider`:

```csharp
services.AddGodotGameSettings();
services.AddSettings<MyGameSettings, MyGameSettingsAdapter>();
services.AddSingleton<ISettingComponentProvider>(settingsComponentProvider);
```

See [Modules]({{ '/docs/systems/petra/godot/modules.html' | relative_url }}) to use a DI container in Godot, and [Framework]({{ '/docs/systems/petra/godot/framework.html' | relative_url }}) for how the package's files are added to your project.

### Example: Settings Screen

`GetSettingsContainer` creates the components for a workspace, with a sub container for each group of settings:

```csharp
public partial class SettingsScreen : Control
{
    [Export]
    private VBoxContainer _list;

    private ISettingsWorkspace<MyGameSettings> _workspace;

    public async Task OpenAsync(ISettingsService settingsService)
    {
        var output = await settingsService.OpenWorkspaceAsync<MyGameSettings>();
        if (!output.IsSuccessful)
        {
            GD.PushError("The settings could not be loaded.");
            return;
        }

        _workspace = output.Data;
        AddComponents(_workspace.GetSettingsContainer());
    }

    // Connect these to your buttons
    private async void OnApplyPressed() => await _workspace.ApplySettingsAsync();

    private void OnUndoPressed() => _workspace.UndoSettingChanges();

    private void AddComponents(ISettingsContainer container)
    {
        _list.AddChild(new Label { Text = container.Name });
        foreach (var component in container.Components)
        {
            _list.AddChild((Node)component);
        }

        foreach (var subContainer in container.SubContainers)
        {
            AddComponents(subContainer);
        }
    }
}
```

### Example: Custom Component

There is no built-in component for text settings yet, but one can be added by extending `SettingComponent<TSetting, TValue>`:

```csharp
[GlobalClass]
public partial class TextSettingComponent : SettingComponent<StringSetting, string>
{
    [Export]
    private Label _nameLabel;

    [Export]
    private LineEdit _input;

    protected override void InitializeComponent(StringSetting setting)
    {
        _nameLabel.Text = SettingHandle.SettingName;
        _input.TextSubmitted += text =>
        {
            // Show the last valid text again if the new one is rejected
            if (!UpdateValue(text).IsSuccessful)
            {
                DisplayValue(CurrentValue);
            }
        };
    }

    protected override void DisplayValue(string value) => _input.Text = value ?? "";
}
```
