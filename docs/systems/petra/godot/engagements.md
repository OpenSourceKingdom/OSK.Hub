---
layout: default
section-id: petra-godot
page-id: Engagements
---

# Engagements: Godot

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Engagements-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Engagements/tree/main/src/OSK.Petra.Godot.Engagements)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Engagements-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Engagements)

## Summary

The Godot integration for [Engagements]({{ '/docs/systems/petra/engagements.html' | relative_url }}) provides a `DamageEvaluator` node that can be configured in the Godot editor with a damage effectiveness resource, defining how effective each damage source type is against each mitigator type along with default values for anything not configured.

The following are key components to the integration library:
- `DamageEvaluator`: A node that implements the `IDamageEvaluator` the engagement system requires
- `DamageEffectivenessDefinitionResource`: The resource that holds the effectiveness values
- `DamageSourceEffectivenessEntry` and `DamageMitigatorEffectiveness`: Base resources for the values of a damage source type and a mitigator type. Inherit from them to provide your game's own types

Use `AddGodotEngagementSystem` to add the engagement system to the DI container, and register your `DamageEvaluator` node as the `IDamageEvaluator`.
