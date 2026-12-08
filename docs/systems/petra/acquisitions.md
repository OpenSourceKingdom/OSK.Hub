---
layout: default
section-id: petra
page-id: Acquisitions
---

# Acquisition

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Petra_Acquisitions-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Acquisitions) [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Acquisitions-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Godot.Acquisitions)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Petra_Acquisitions-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Acquisitions) [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Acquisitions-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Acquisitions)

## Summary

Acquisitions encompasses anything that can be acquired, or obtained. This can include a variety of uses, from purchasing an item in a shop, to queuing multiple infantry units, to tracking upgrade unlocks (level 1, 2, ..), and even including tech trees of hundreds of choices.

The core concept is that of an `AcquisitionHub` returning requests for an acquisition list to an `IAcquirer`. A hub is simply a focal point for acquisitions to be processed and retrieved. Each hub presents a list of `IAcquisitionDefinition` to the core system, which then will determine if the acquisition is a single choice or a multi-choice path. Whatever the case, acquisitions are returned to an acquirer whom is requesting an `IAcquisitionView`. The view is a tailored catalog of acquisitions available to a given acquirer at the time the view is returned. This view is generated from an acquisition mechanism that allows validating choices and path against the acquirer for various requirements and costs. Acquirers are flexible to be either the entire player or an individual character. This allows for supporting scenarios where a character has certain items or abilities and can adjust the cost or availability of an item based on the specific acquirer requesting the page of acquisition choices. Each hub and choice has a configuration that can impact how long it takes to acquire, pricing information, queue limits, and more.

The core `IAcquisitionSystem` needs to be updated per frame but it manages acquisitions of all the hubs that have been used with it.

### Example

You provide the hub and what it offers. Costs and build times come from optional `IAcquisitionCostProvider` and `IAcquisitionHoldProvider` implementations on each definition's configuration.

```csharp
services.AddAcquisitions();

public class Barracks(int ownerId, IEnumerable<IAcquisitionDefinition> units) : IAcquisitionHub
{
    public int OwnerId => ownerId;
    public Guid Id { get; } = Guid.NewGuid();
    public Guid GroupId => Id;
    public AcquisitionHubConfiguration Configuration { get; } = new() { MaxPendingAcquisitions = 5 };

    public IEnumerable<IAcquisitionDefinition> GetAcquisitions() => units;

    public void ProcessAcquisition(AcquisitionCompleteContext context)
    {
        if (context.Success)
        {
            // Spawn context.Acquireable for context.Acquirer
        }
    }
}

acquisitionSystem.AddHub(barracks, new AcquisitionHubState { HubId = barracks.Id });

// A view is what this hub offers this acquirer right now, e.g. for a build menu
var view = acquisitionSystem.GetAcquisitionView(barracks, player);
view.Update(playerBank); // Refreshes availability and affordability against the player's provisions

var infantry = view.Acquisitions.OfType<IAcquisitionChoice>().First();
var result = infantry.InitiateAcquisition(playerBank);
if (result.Success)
{
    // The system checks affordability but does not spend; deduct the cost yourself
    playerBank.Expend(result.ExpenditureSummary.Details.Values.Select(detail => new Provision(detail.Id, detail.RequiredAmount)));
}

// Every frame: advances holds such as build timers, then calls ProcessAcquisition
acquisitionSystem.Update(deltaTime);
```


### Godot 

A Godot integration exists and helps to configure the choices that a hub possesses, along with how it functions in the application. 