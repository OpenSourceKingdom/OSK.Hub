---
layout: default
section-id: petra
page-id: Math
---

# Math

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Petra_Math-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Math)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Petra_Math_Formulas-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Math.Formulas) [![NuGet](https://img.shields.io/badge/NuGet-View_Petra_Math_Provisions-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Extensions.Petra.Math.Provisions)

## Summary

The math APIs provide an enhancement to standard System Math so that certain aspects of higher level math operations can be more easily configured within a game editor UI. This includes concepts such as math formulas which can be used to perform math function operations like Polynomial, Stepwise, and similar calculations in an easily shared and configurable manner for applications.

### Example

```csharp
// Cost of the nth unit: 50 + 10n
IFormula unitCost = PolynomialFormula.Linear(10, 50);
unitCost.Calculate(5); // 100

// Reward tiers: 1 below 10 kills, 2 from 10, 3 from 25
IFormula rewardTier = new StepwiseFormula(new Step(0, 1), new Step(10, 2), new Step(25, 3));
rewardTier.Calculate(12); // 2

// OSK.Extensions.Petra.Math.Provisions: every unit owned makes the next one 10% more expensive
// (gold is a provision id, see Provisions)
var scaler = new ProvisionScaler(new ExponentialFormula(1.1), ScalingMode.Multiply);
IEnumerable<Provision> nextCost = scaler.Scale([new Provision(gold, 100)], count: unitsOwned);
```

See the [Math documentation](https://opensourcekingdom.github.io/OSK.Petra.Math/docs/overview.html) for each formula, the scaling modes, and the API reference.

## Engine Support

- [Godot]({{ '/docs/systems/petra/godot/math.html' | relative_url }}): Resources to configure formulas in the inspector
