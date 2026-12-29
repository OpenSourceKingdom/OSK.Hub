---
layout: default
section-id: petra-godot
page-id: Achievements
---

# Achievements: Godot

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Achievements-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Achievements/tree/main/src/OSK.Petra.Godot.Achievements)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Achievements-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Achievements)

## Summary

The Godot integration for [Achievements]({{ '/docs/systems/petra/achievements.html' | relative_url }}) provides resources to configure achievements and their requirements in the inspector, and chooses the platform that the game is running on.

The key components are:
- `AchievementDefinitionResource`: An achievement, with its name, icon, requirements, prerequisites, and platform ids
- `IncrementalRequirementResource`: A requirement that counts events until a number is reached, such as 100 kills
- `StandardTargetMatcher`: Limits a requirement to certain targets, by their tags or by resources that implement `IAchievementTargetDescriptor`
- `AchievementSessionPolicyResource`: Decides when progress counts, and whether it's kept between sessions
- `AchievementInformationResource`: Lists the game's achievements
- `AchievementDefinitionProvider`: A node that provides the achievements from that resource to the achievement system
- `AchievementRequirementResource<TProgressEvent, TProgress>`: The base class for your own requirements

## Setup

1. Create an `AchievementDefinitionResource` for each achievement, and add its requirements
2. Create an `AchievementInformationResource`, and add the achievements to it
3. Add an `AchievementDefinitionProvider` node to your scene, and assign the resource to it
4. Register the services with that node. To save progress between runs, also add the `OSK.Petra.Achievements.Storage.Local` package:

```csharp
services.AddGodotAchievementSystem(achievementDefinitionProvider);
services.AddLocalAchievementStorage(ProjectSettings.GlobalizePath("user://Achievements"));
```

The ids of achievements and requirements are created automatically and identify saved progress, so don't change them once the game is released. Duplicating a resource also copies its ids, so clear them on the copy to get new ones.

See [Modules]({{ '/docs/systems/petra/godot/modules.html' | relative_url }}) to use a DI container in Godot, and [Framework]({{ '/docs/systems/petra/godot/framework.html' | relative_url }}) for how the package's files are added to your project.

### Example: Counting Events

`IncrementalRequirementResource` counts every `IIncrementalAchievementEvent` that its target matcher accepts, or all of them if it doesn't have one:

```csharp
public class EnemyTarget(Guid enemyTypeId, params string[] tags) : IAchievementTarget
{
    public Guid Id => enemyTypeId; // The type of enemy, not a single instance of it

    public string[] AchievementTags => tags;
}

public class EnemyDefeated(IAchievementTarget enemy) : IIncrementalAchievementEvent
{
    public IAchievementTarget Target => enemy;
}

// Counts for requirements with a StandardTargetMatcher that lists the "boss" tag
await session.ProcessEventAsync(new EnemyDefeated(new EnemyTarget(dragonTypeId, "boss", "flying")));
```

### Choosing a Platform

The platform is chosen when the game starts:

| Where the game is running | Platform |
|---|---|
| An export with the custom feature `steam` | Steam |
| Android | Google Play |
| iOS | Apple Game Center |
| Anywhere else | None |

The platform must also be registered with `AddAchievementPlatform`, as described in [Platforms]({{ '/docs/systems/petra/achievements.html' | relative_url }}#platforms). To choose it yourself, such as to use Steam in the editor, set the option:

```csharp
services.AddGodotAchievementSystem(achievementDefinitionProvider, options => options.Platform = AchievementPlatformName.Steam);
```
