---
layout: default
section-id: petra-godot
page-id: Acquisitions
---

# Acquisitions: Godot

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Acquisitions-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Acquisitions/tree/main/src/OSK.Petra.Godot.Acquisitions)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Acquisitions-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Acquisitions)

## Summary

The Godot integration for [Acquisitions]({{ '/docs/systems/petra/acquisitions.html' | relative_url }}) helps to configure the choices that a hub possesses, along with how they function in the application.

The following are key components to the integration library:
- `AcquisitionDefinitionResource`: Defines a choice, and the choices that follow it. Following choices automatically depend on the ones before them, which is how tech trees are created
- `AcquireableResource`: The thing that is acquired. Inherit from it to add your own data, such as a name or scene, and add `[Tool]` to the class so the editor can assign it
- `AcquisitionConfigurationResource`: Configures how a choice can be acquired, with its limits, requirements, cost, and hold
- `AcquisitionDependencyRequirementResource`: Requires other choices to be acquired first
- `ScalingProvisionCostProviderResource`: Sets a cost in [Provisions]({{ '/docs/systems/petra/godot/provisions.html' | relative_url }}) that can be scaled
- `TimerHoldProviderResource`: Sets how long an acquisition takes, such as a build time

For your own rules, inherit from `AcquisitionRequirementResource`, `AcquisitionCostProviderResource`, or `AcquisitionHoldProviderResource`.

Use `AddGodotAcquisitions` to add the acquisition system to the DI container.
