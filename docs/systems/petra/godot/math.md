---
layout: default
section-id: petra-godot
page-id: Math
---

# Math: Godot

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Godot_Math-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Math/tree/main/src/OSK.Petra.Godot.Math.Formulas)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Godot_Math_Formulas-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Godot.Math.Formulas)

## Summary

The Godot integration for [Math]({{ '/docs/systems/petra/math.html' | relative_url }}) allows setting formulas as resources with the inspector, so values such as costs or rewards can be balanced without changing code.

Each type of formula has its own resource:
- `PolynomialFormulaResource`: Its terms are either set explicitly, or as a list of coefficients in order of their power
- `StepwiseFormulaResource`: Configured with a `StepResource` for each step
- `ExponentialFormulaResource`
- `LogarithmicFormulaResource`

They all inherit from `FormulaResource`, so exporting that type lets you pick any of them in the inspector.

### Example

```csharp
public partial class Shop : Node
{
    [Export]
    private FormulaResource _unitCost;

    public double GetCost(int unitsOwned) => _unitCost.GetFormula().Calculate(unitsOwned);
}
```
