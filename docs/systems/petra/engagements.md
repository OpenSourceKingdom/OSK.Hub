---
layout: default
section-id: petra
page-id: Engagements
---

# Engagements

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Petra_Engagements-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Engagements) [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Engagements-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Godot.Engagements)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Petra_Engagements-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Engagements) [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Engagements-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Engagements)

## Summary

Engagements is a reusable combat calculator. An application describes who is fighting, what they strike with, and what protects them, and the engagement system resolves the fight strike by strike. This works for one-on-one duels, team battles, RPG encounters, or any other combat that can be described as attackers and defenders.

The system acts as a calculation kernel rather than a full combat game loop: it reports what happened in a fight, and the application decides how to apply those results to its own game rules (removing health, destroying units, awarding experience, etc.).

A scenario is made up of one or more matchups, where an initiator strikes a target at a given distance. Participants carry damage sources (e.g. weapons) and damage mitigators (e.g. armor). Each damage source defines its strike range, damage range, and critical chance, while each mitigator defines how much protection it provides on a strike. A required `IDamageEvaluator` decides how effective a type of damage source is against a type of mitigator, such as piercing against plate, which allows applications to define their own damage type systems.

Scenarios can be run in two ways:
- **Assessment**: runs the scenario once and reports every strike, including its true damage and how well it was mitigated
- **Prediction**: runs the scenario many times and averages the results into a prediction of which side is favored

Matchups can be further configured to control randomness (including a "most likely" mode for repeatable, expected results), friendly fire between allied participants, and counter strikes. Modifiers, such as buffs or special abilities, can be attached to participants, damage sources, mitigators, or an entire scenario and can activate at different phases of a fight based on configured chances, conditions, and durations. The analyzer that resolves matchups can also be replaced with a custom implementation if the standard strike resolution does not fit a game's needs.

### Godot

The Godot integration provides a `DamageEvaluator` node that can be configured in the Godot editor with a damage effectiveness resource, defining how effective each damage source type is against each mitigator type along with default values for anything not configured.
