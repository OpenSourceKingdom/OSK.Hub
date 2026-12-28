---
layout: default
section-id: petra-godot
page-id: Overview
---

# Petra: Godot

## Overview

Petra's Godot integrations let you use the [core libraries]({{ '/docs/systems/petra/overview.html' | relative_url }}) in a Godot C# project. They add nodes and resources that can be configured in the Godot editor, and extensions that register everything a library needs with a DI container.

These pages only cover what the integrations add. Each one links to the core library's page, which explains the concepts behind it. Use the dropdown above the sidebar to switch between the two.

## Getting Started

1. Add the package for the library you want to your Godot project. Its core library is included automatically
2. Build the project. The package's nodes and resources are copied into a `PetraFramework` directory, where Godot can find them. See [Framework]({{ '/docs/systems/petra/godot/framework.html' | relative_url }}) for how this works, and why the directory should be ignored by source control
3. Set up a DI container for your scene using [Modules]({{ '/docs/systems/petra/godot/modules.html' | relative_url }}), and add the library's services to it

## Libraries Without an Integration

Some core libraries, such as [Probabilities]({{ '/docs/systems/petra/probabilities.html' | relative_url }}), don't need anything specific to Godot and can be used directly.
