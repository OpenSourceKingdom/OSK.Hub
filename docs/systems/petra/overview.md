---
layout: default
section-id: petra
page-id: Overview
---

# Petra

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

Engine-specific setup, such as the Godot build process described in [Framework]({{ '/docs/systems/petra/framework.html' | relative_url }}), only applies when using that engine's integration packages.