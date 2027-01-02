---
layout: default
section-id: petra-godot
page-id: Abilities
---

# Abilities: Godot

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Abilities-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Abilities/tree/main/src/OSK.Petra.Godot.Abilities)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Abilities-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Abilities)

## Summary

The Godot integration for [Abilities]({{ '/docs/systems/petra/abilities.html' | relative_url }}) provides resources to configure abilities, effects, cooldowns, lifetimes, and schedulers from the Godot editor or via code. The following are key components to the integration library:
- `AbilityResource`: Defines an ability along with its base stats, icon, and effects. The stats can be scaled by a user's level or state by overriding `ToAbilityDetails`
- `EffectResource`: A base resource for effects. Inherit from it to define what an effect does when it is applied and removed
- `TargetingResource`: A base resource for how an ability picks its targets. Built-in options cover shapes and rays in both 2D and 3D, targets designated by a player or AI, and the user itself
- `TargetValidatorResource`: A base resource for conditions a target must meet. The built-in `RelationshipTargetValidatorResource` allows targets by their owner and team, such as only enemies

Use `AddGodotAbilitySystem` to add the ability system to the DI container.
