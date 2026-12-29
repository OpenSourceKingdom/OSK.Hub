---
layout: default
section-id: petra
page-id: Achievements
---

# Achievements

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Petra_Achievements-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Achievements)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Petra_Achievements-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Achievements) [![NuGet](https://img.shields.io/badge/NuGet-View_Petra_Achievements_Local_Storage-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Achievements.Storage.Local)

## Summary

Achievements is a system for tracking what players accomplish in a game. The game describes its achievements and reports what happens, and the library handles progress, prerequisites, milestones, and saving. It can also keep a platform, such as Steam or Google Play, up to date with the same progress.

Achievements are tracked in sessions. A session belongs to one player and lasts for as long as the game needs it to, such as a match, a level, or a menu. When it ends, the game reports whether the player succeeded, failed, or abandoned it.

The key components are:
- `IAchievementSystem`: The entry point. It starts a session for a player
- `IAchievementSession`: Tracks one player's achievements, and raises events when they make progress, reach a milestone, or unlock or complete an achievement
- `IAchievementDefinition`: An achievement as it's configured in the game, with the requirements to complete it
- `IAchievementRequirement`: Something the player has to do. It decides which events count, and updates the progress
- `IAchievementProgressEvent`: Something that happened in the game, such as defeating an enemy
- `IAchievementDefinitionProvider`: Implemented by the application to provide its achievements
- `IAchievementProgressRepository`: Saves the progress of players. Without one, progress is only kept in memory
- `IAchievementPlatform`: Connects a platform. It's optional, and achievements work the same without one

Each achievement can be configured further:
- **Prerequisites**: the achievement is locked, and its progress doesn't count, until other achievements are completed
- **Milestones**: an event is raised at every 10%, 25%, or 50% of progress
- **Session policy**: progress can count immediately or only when a session ends a certain way, and can be kept between sessions or have to be completed in a single one

### Example

```csharp
public record EnemyDefeated(string EnemyType) : IAchievementProgressEvent;

public class DefeatEnemies(Guid id, string enemyType, int amount) : IAchievementRequirement
{
    public Guid Id => id;

    public IAchievementProgress GetInitialProgressState()
        => new IncrementalProgress { RequirementId = id, CurrentValue = 0, TargetValue = amount };

    public bool CanProcess(IAchievementProgressEvent progressEvent)
        => progressEvent is EnemyDefeated defeated && defeated.EnemyType == enemyType;

    public void ProcessEvent(AchievementProgressionContext context)
    {
        if (context.TryGetProgress(id, out var current) && current is IncrementalProgress progress)
        {
            context.SetProgress(id, progress with { CurrentValue = progress.CurrentValue + 1 });
        }
    }
}

// MyAchievementDefinitionProvider is your own service that returns the game's achievements
services.AddLogging();
services.AddAchievementSystem();
services.AddLocalAchievementStorage(saveDirectory); // From OSK.Petra.Achievements.Storage.Local
services.AddSingleton<IAchievementDefinitionProvider, MyAchievementDefinitionProvider>();

var achievementSystem = serviceProvider.GetRequiredService<IAchievementSystem>();
var output = await achievementSystem.StartSessionAsync("player-1");
if (output.IsSuccessful)
{
    var session = output.Data;
    session.OnAchievementEvent += achievementEvent =>
    {
        if (achievementEvent is AchievementCompletedEvent completed)
        {
            Console.WriteLine($"{completed.Achievement.Name} completed!");
        }
    };

    await session.ProcessEventAsync(new EnemyDefeated("dragon"));

    await session.EndAsync(AchievementSessionResult.Succeeded); // Or Failed, or Abandoned
}
```

## Platforms

There are no packages for Steam, Google Play, or Apple Game Center yet, but a platform can be connected by implementing `IAchievementPlatform` and describing it with an `AchievementPlatformDescriptor`:

```csharp
public class SteamPlatformDescriptor : AchievementPlatformDescriptor<SteamPlatform>
{
    public override AchievementPlatformName PlatformName => AchievementPlatformName.Steam;
}

services.AddAchievementSystem(options => options.Platform = AchievementPlatformName.Steam);
services.AddAchievementPlatform<SteamPlatformDescriptor>();
```

A game can register every platform it supports, and only the chosen one is created. Completed achievements are sent to the platform right away, and other progress is sent when the session ends. If the platform can't be reached, progress is still saved and is sent again later.

See the [Achievements documentation](https://opensourcekingdom.github.io/OSK.Petra.Achievements/docs/overview.html) for session policies, saving custom progress, platform details, and the API reference.

## Engine Support

- [Godot]({{ '/docs/systems/petra/godot/achievements.html' | relative_url }}): Achievements and requirements that are configured in the inspector, and platform selection for each export
