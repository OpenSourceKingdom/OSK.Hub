---
layout: default
section-id: petra
page-id: Abilities
---

# Abilities

### Links
*Source*: [![GitHub](https://img.shields.io/badge/GitHub-View_Petra_Abilities-black?style=flat&logo=github)](https://github.com/OpenSourceKingdom/OSK.Petra.Abilities)

*Packages*: [![NuGet](https://img.shields.io/badge/NuGet-View_Petra_Abilities-blue?style=flat&logo=nuget)](https://www.nuget.org/packages/OSK.Petra.Abilities)

## Summary

Abilities is a reusable system for executing abilities and tracking the effects they apply. It handles the parts most games rebuild for every project: costs, cooldowns, cast times, target selection, chance rolls, effects that last and tick over time, stacking, and effects that block abilities (stuns, silences) or remove other effects (cleanses).

The system decides when things happen and reports them through events, while the application decides what happens: an effect's `Apply` method is where damage is dealt or a stat is changed.

An `IAbility` is a container for one or more `IEffect`s. These are core definitions shared by everyone, while `AbilityDetails` and `EffectDetails` hold the values for a single user, such as cost, cooldown, chance, and duration. This allows a level 3 fireball to be stronger than a level 1 fireball without defining it twice.

Each part of an ability can be configured or replaced with a custom implementation:
- **Targeting**: an `IAbilityTargetProvider` picks the targets for an ability, and each effect decides which of them it applies to. One ability can damage enemies, heal allies, and buff its user
- **Lifetimes**: how long an effect lasts. Built-in options cover a set duration, permanent effects, and effects that end when the target moves too far away
- **Schedulers**: when an effect runs during its lifetime, such as once every second
- **Modifiers**: change an ability or effect for a single use, such as a cheaper spell or a longer burn

Costs are described using [Provisions]({{ '/docs/systems/petra/provisions.html' | relative_url }}), and chance rolls use [Probabilities]({{ '/docs/systems/petra/probabilities.html' | relative_url }}).

### Example

```csharp
services.AddProbabilities(); // Required: used for chance rolls
services.AddAbilitySystem();

public class FireDamage : IEffect
{
    public Guid Id { get; } = Guid.NewGuid();
    public string Name => "Fire Damage";
    public string Description => "Burns an enemy";
    public string[] Tags => ["fire"];
    public EffectTargeting Targeting => EffectTargeting.Required;
    public EffectStackIncrementBehavior StackIncrementBehavior => EffectStackIncrementBehavior.Add;
    public EffectStackReductionBehavior StackReductionBehavior => EffectStackReductionBehavior.All;

    public bool CanApplyTo(IAbilityUser user, IAbilityTarget target) => user.TeamId != target.TeamId;

    public void Apply(IEffectContext context) => ((Unit)context.Owner).TakeDamage(5);

    public void Remove(IEffectContext context) { }
}

// Returned by the hero's GetAbilityDetails
var fireballDetails = new AbilityDetails
{
    Ability = fireball,
    RequiredProvisions = [new Provision(mana, 30)],
    ExecutionTime = TimeSpan.FromSeconds(1.5),
    Cooldown = new AbilityCooldown { Duration = TimeSpan.FromSeconds(8) },
    TargetProvider = new ClickTargetProvider(), // Your own targeting
    Effects =
    [
        new EffectDetails
        {
            Effect = new FireDamage(),
            Lifetime = new DurationLifetime(TimeSpan.FromSeconds(6)),
            Scheduler = new IntervalScheduler(TimeSpan.FromSeconds(1)) // 5 damage every second
        }
    ]
};

var abilities = abilitySystem.AddUser(hero);
abilities.AbilityEvent += abilityEvent => UpdateAbilityBar(abilityEvent);

if (abilities.TryGetHandler(fireball.Id, out var handler))
{
    handler.Execute();
}

// Every frame, to advance casts, cooldowns, and effects
abilitySystem.Update(deltaTime);
```

See the [Abilities documentation](https://opensourcekingdom.github.io/OSK.Petra.Abilities/docs/overview.html) for how an execution runs step by step, showing timers, stacking, blocking abilities, and the API reference.

## Engine Support

- [Godot]({{ '/docs/systems/petra/godot/abilities.html' | relative_url }}): Resources to configure abilities, effects, and targeting in the editor
