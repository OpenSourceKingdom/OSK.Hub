---
layout: default
section-id: petra-godot
page-id: Provisions
---

# Provisions: Godot

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Provisions-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Provisions/tree/main/src/OSK.Petra.Godot.Provisions)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Provisions-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Provisions)

## Summary

The Godot integration for [Provisions]({{ '/docs/systems/petra/provisions.html' | relative_url }}) serves primarily as a shared data configuration library for provisions that can be used within a godot game application. The following are key components to the integration library:
- `ProvisionDefinition`: Defines a provision type. For example, Gold. This allows reusing the same definition across multiple game entities when configuring a scene, and configuring a provision type in a single place. Allows configuring icons, descriptions, etc. for definition data that can be referenced in-game
- `ProvisionResource`: Utilized as a resource to specify a provision for a game entity. For example, you can set an array of provisions for a barracks entity that takes 100 gold, 25 lumber, etc. This Links a definition for reusing known definitions across multiple provisions of the same type
- `ProvisionDefinitionRepository`: Provides the ability to add a set of provision definitions to an in-game manager so that it can be included as a node in the DI container. This may be desired in some cases during runtime where you want to get the information from a shared provision definition, but don't immediately have access to it.

## Setup

In order for the definition repository to function, users will need to:
- Add the repository to a game scene (global or not) and configure it with the definition resources needed
- Add the repository to the DI chain. If using the Petra DI setup, you can utilize the [extensions]({{ '/docs/systems/petra/godot/dependency-injection.html' | relative_url }}) to add a node for the interface or the class directly
