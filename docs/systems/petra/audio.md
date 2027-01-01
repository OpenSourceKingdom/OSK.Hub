---
layout: default
section-id: petra
page-id: Audio
---

# Audio

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Petra_Audio-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Audio)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Petra_Audio-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Audio)

## Summary

Audio is a system for playing a game's music, sound effects, and dialogue. The game describes its audio and groups, and the library handles limits, priorities, pausing, looping, and following game entities. The engine only plays the audio.

Each time an audio is played, it gets its own voice. A voice can be heard everywhere or play at a 2D or 3D position, and it's always safe to use, even after it has ended.

The key components are:
- `IAudioSystem`: The entry point. It creates and plays voices, and gives access to the groups
- `IAudioVoice`: One playing of an audio, which can be paused, reset, or stopped, and has its own volume and playback time
- `ISpatialAudioVoice`: A voice at a position in the game, which can be moved
- `IAudioGroup`: Controls all the audio of a group at once, such as music or voice chat. The `Master` group always exists and holds every other group
- `IAudioDefinition` and `IAudioGroupDefinition`: Describe an audio or a group, and its rules
- `IAudioEngine`: Plays the audio with a game engine

Each audio and group can be configured further:
- **Limits**: how many voices can play at once, for an audio, a group, or the whole game. At a limit, a voice with a higher priority replaces one with a lower priority
- **Repeat delay**: the time before the same audio can start again, so that picking up ten coins at once plays one sound instead of ten
- **Pausing**: whether a group is paused along with the game, or keeps playing in a pause menu

### Example

```csharp
// myEngine is an IAudioEngine, either your own or from an engine integration
services.AddLogging();
services.AddSingleton<IAudioEngine>(myEngine);
services.AddAudioSystem(options => options.MaxVoices = 64);

// music, explosion, and rain are audio definitions
var audio = serviceProvider.GetRequiredService<IAudioSystem>();
audio.Play(explosion, AudioPlacement.At(new Vector3(10, 0, 5)));

var output = audio.Play(music, new AudioVoiceOptions { Volume = 0.5f });
if (output.IsSuccessful)
{
    output.Data.PlaybackTime = TimeSpan.FromSeconds(30);
}

// Stops when the token is cancelled, such as when a level is unloaded
audio.Play(rain, levelUnloaded.Token);

// Volumes are from 0 to 1
audio.Groups[AudioGroupName.Master].Volume = 0.8f;
audio.Groups["Music"].IsMuted = true;

audio.PauseGroups(); // Every group that allows pausing
audio.ResumeGroups();

// Once every frame, unless the engine integration does it
audio.Update(deltaTime);
```

Errors are logged and returned instead of thrown, so most games can ignore the output of `Play`. To create a voice without starting it, use `CreateVoice`, and call `Play` on the voice later.

Volumes aren't saved by the library. [Settings]({{ '/docs/systems/petra/settings.html' | relative_url }}) can be used to save them, and to let players change them.

See the [Audio documentation](https://opensourcekingdom.github.io/OSK.Petra.Audio/docs/overview.html) for voices, limits, pausing, connecting other engines, and the API reference.

## Engine Support

- [Godot]({{ '/docs/systems/petra/godot/audio.html' | relative_url }}): A node that plays the audio, and audio and groups that are configured in the inspector
