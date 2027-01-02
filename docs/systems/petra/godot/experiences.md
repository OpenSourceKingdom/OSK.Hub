---
layout: default
section-id: petra-godot
page-id: Experiences
---

# Experiences: Godot

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Experiences-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Experiences/tree/main/src/OSK.Petra.Godot.Experiences)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Experiences-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Experiences)

## Summary

The Godot integration for [Experiences]({{ '/docs/systems/petra/experiences.html' | relative_url }}) provides several scripts and other files to configure and setup experiences via the Godot editor. Additionally, the godot implementations are setup to allow creation via constructors independent of the editor if it is easier to create those via code rather than through an editor directly.

The following are key components to the integration library:
- `ExperienceResource`: Configures an experience, such as a quest, and the enumerator that progresses it
- `SequentialEnumeratorResource`: Progresses through its challenges in order, without checking other experiences or previous decisions
- `FixedChallengeResource`: A challenge that always has the objectives assigned to it
- `GoalObjectiveResource`: A counter to reach, such as collecting 5 ore
- `LimitObjectiveResource`: A counter that must not be reached, such as taking 5 hits
- `CustomCounterObjectiveResource`: A counter where every value can be configured
- `AlarmObjectiveResource`: A timer that fails the objective if it goes off
- `DurationObjectiveResource`: A timer that fails the objective if its duration is not met

For your own logic, inherit from `ExperienceEnumeratorResource`, `ExperienceChallengeResource`, or `ChallengeObjectiveResource`.

Use `AddGodotExperiences` to add the experience services to the DI container.
