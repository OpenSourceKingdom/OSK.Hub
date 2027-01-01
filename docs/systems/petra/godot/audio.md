---
layout: default
section-id: petra-godot
page-id: Audio
---

# Audio: Godot

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Audio-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Audio/tree/main/src/OSK.Petra.Godot.Audio)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Audio-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Audio)

## Summary

The Godot integration for [Audio]({{ '/docs/systems/petra/audio.html' | relative_url }}) plays the audio with Godot's audio players, and provides resources to configure audio and groups in the inspector.

The key components are:
- `AudioEngine`: A node that plays the audio and updates the audio system every frame
- `AudioDefinitionResource`: An audio, with its stream, group, limits, and whether it loops
- `AudioGroupDefinitionResource`: A group, with its default volume, priority, and limits
- `PlayAt` and `PlayFollowing`: Extensions of `IAudioSystem` that play audio at a position or make it follow a node, in 2D or 3D

## Setup

1. Create an `AudioGroupDefinitionResource` for each group, such as `Music` and `SFX`. `Master` is created for you
2. Add an `AudioEngine` node that stays for the whole game, such as in an autoload scene, and list the groups on it
3. Create an `AudioDefinitionResource` for each audio, and assign its group and stream
4. Register the services, with the node as the `IAudioEngine`:

```csharp
services.AddSingleton<IAudioEngine>(audioEngine);
services.AddGodotAudioSystem();
```

The node needs the audio system to be injected into it. A `GameServiceModule` does this for its child nodes. Without modules, do it after building the services:

```csharp
DependencyInjector.InjectDependencies(serviceProvider, audioEngine);
```

See [Modules]({{ '/docs/systems/petra/godot/modules.html' | relative_url }}) to use a DI container in Godot, and [Framework]({{ '/docs/systems/petra/godot/framework.html' | relative_url }}) for how the package's files are added to your project.

### Example: Playing Audio

```csharp
public partial class Vehicle : Node3D
{
    [Export]
    private AudioDefinitionResource _horn;

    [Export]
    private AudioDefinitionResource _engineLoop;

    [Export]
    private AudioDefinitionResource _explosion;

    [Inject]
    private IAudioSystem Audio { get; set; }

    public void Honk() => Audio.Play(_horn); // Heard everywhere

    public void StartEngine() => Audio.PlayFollowing(_engineLoop, this);

    public void Explode()
    {
        Audio.PlayAt(_explosion, GlobalPosition);
        QueueFree(); // Also stops the engine, because looping audio can't outlive the node it follows
    }
}
```

When a node is removed, audio that follows it plays to its end where the node last was. Set `WhenTargetRemoved` to `Stop` on the audio to cut it off instead.

### Audio Buses

Each group plays on the Godot audio bus with its name, which is created when the game runs if it doesn't exist. To add effects such as reverb to a group, add a bus with its name in Godot's **Audio** panel. The volume of the group replaces the volume of the bus.

### Pausing

Pausing Godot's scene tree doesn't pause audio, so that menus can still play it. Pause the groups as well:

```csharp
GetTree().Paused = true;
audio.PauseGroups();
```

Turn off `AllowPausing` on groups that should keep playing, such as music.
