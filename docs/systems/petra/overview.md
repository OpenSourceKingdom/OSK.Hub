---
layout: default
section-id: petra
page-id: Overview
---

# Petra: Core

## Overview

Petra, the 'rock', hearkening to Peter whom God built the church, is meant to serve as a foundation for game development. It provides support for C# style engines for a vast amount of logic in a modular, flexible manner. 

Each library is meant to operate as independently as it can from others in order to allow develoeprs to determine what they will and will not use from the framework and SDKs. The goal of OSK is to provide meaningful shared logic and reusable libraries where users desire it most; however, the Petra framework aims to be a complete game framework that covers most traditional game functions in a configurable manner, in order to help reduce the burden of development of games in most use cases.

If a use case does not easily work in any of the official packages, please reach out and discuss what may be missing in current or nonexistent libraries and it may be considered viable as a new library in the OSK space.

## How the Pieces Fit

Petra libraries come in two layers:

| Layer | Naming | What it contains | Required |
|---|---|---|---|
| Core | `OSK.Petra.{LibraryName}` | Engine-agnostic logic, contracts, and data models | Yes |
| Engine integration | `OSK.Petra.{EngineName}.{LibraryName}` | Petra's implementation of the core contracts for a specific engine (currently Godot) | No |

The engine integrations are how Petra itself uses the core libraries, not the only way to use them. For any library, you can:
- **Use** the provided engine integration as-is
- **Replace** it with your own implementation of the core contracts
- **Skip** it and call the core library directly from your own engine code

Engine-specific setup, such as the Godot build process described in [Framework]({{ '/docs/systems/petra/godot/framework.html' | relative_url }}), only applies when using that engine's integration packages.

Each library has a single repository, `OSK.Petra.{LibraryName}`, which contains its core library and its engine integrations. They are published as separate packages, so you only add the ones you need. The exception is [Dependency Injection]({{ '/docs/systems/petra/godot/dependency-injection.html' | relative_url }}), as its Godot extensions have their own repository.

## Finding Your Way Around

The docs are split the same way as the libraries. Use the dropdown above the sidebar to switch between them:

- **Core Library**: what each library does and how to use it from any C# engine or application. Start here, as these concepts apply to every engine
- **[Godot]({{ '/docs/systems/petra/godot/overview.html' | relative_url }})**: what the Godot integration adds to each library, and how to set it up

Switching keeps you on the same library, or opens the overview if there is no matching page.

Most libraries also have their own documentation site with more details and the API reference, which is linked from their core page.
