WearAndTear uses a set of BlockEntityBehaviors to create a part based durability system for BlockEntities.

# Behaviors
## [PartController](https://github.com/InsanityGod/WearAndTear/blob/master/WearAndTear/Code/Behaviours/PartController.cs)
Behavior Code: `wearandtear:PartController`

This is behavior is required to use the durability system as it is what manages all the parts.

## [Part](https://github.com/InsanityGod/WearAndTear/blob/master/WearAndTear/Code/Behaviours/Part.cs)
Behavior Code: `wearandtear:Part`

This is the base class that defines a part, any part with modified logic has to inherit from this.

Accepts: [`PartProps`](https://github.com/InsanityGod/WearAndTear/blob/master/WearAndTear/Config/Props/PartProps.cs)

## [ProtectivePart](https://github.com/InsanityGod/WearAndTear/blob/master/WearAndTear/Code/Behaviours/Parts/Protective/ProtectivePart.cs) & [OptionalProtectivePart](https://github.com/InsanityGod/WearAndTear/blob/master/WearAndTear/Code/Behaviours/Parts/Protective/OptionalProtectivePart.cs)
Behavior Codes: `wearandtear:ProtectivePart` & `wearandtear:OptionalProtectivePart`

These are parts that provide bonuses to other parts.

Accepts: [`ProtectivePartProps`](https://github.com/InsanityGod/WearAndTear/blob/master/WearAndTear/Config/Props/ProtectivePartProps.cs)

## [ItemPart](https://github.com/InsanityGod/WearAndTear/blob/master/WearAndTear/Code/Behaviours/Parts/Abstract/ItemPart.cs)
Behavior Code: `N/A`

This is the base class for item parts (since pretty much all blocks handle their item differently...), for implementations see [`HelveItemPart`](https://github.com/InsanityGod/WearAndTear/blob/master/WearAndTear/Code/Behaviours/Parts/Item/HelveItemPart.cs) & [`PulverizerItemPart`](https://github.com/InsanityGod/WearAndTear/blob/master/WearAndTear/Code/Behaviours/Parts/Item/PulverizerItemPart.cs).

## [RepairItem](https://github.com/InsanityGod/WearAndTear/blob/master/WearAndTear/Code/Behaviours/RepairItem.cs)
Behavior Code: `wearandtear:RepairItem`

This is the behavior that makes it so an item can repair a Part.

Accepts: [`RepairItemProps`](https://github.com/InsanityGod/WearAndTear/blob/master/WearAndTear/Config/Props/RepairItemProps.cs)

# Properties
The main properties of a part are defined in [`PartProps`](https://github.com/InsanityGod/WearAndTear/blob/master/WearAndTear/Config/Props/PartProps.cs) but custom parts may accept extra properties, which can be found in the [`Config/Props`](https://github.com/InsanityGod/WearAndTear/tree/master/WearAndTear/Config/Props) folder.

# Decay
Decay is calculated by the [`IDecayEngine`](https://github.com/InsanityGod/WearAndTear/blob/master/WearAndTear/Code/Interfaces/IDecayEngine.cs) [implementations](https://github.com/InsanityGod/WearAndTear/tree/master/WearAndTear/Code/DecayEngines) that are registered at [`WearAndTearModSystem.DecayEngines`](https://github.com/InsanityGod/WearAndTear/blob/master/WearAndTear/Code/WearAndTearModSystem.cs#L28), which use the `Props.AvgLifeSpanInYears` and other factors (such as being sheltered) to calculate how much damage it should have taken.

Each part can specify the types of decay they are affected by in the [`PartProps`](https://github.com/InsanityGod/WearAndTear/blob/master/WearAndTear/Config/Props/PartProps.cs), if multiple are specified it will become the average of them (to ensure that `Props.AvgLifeSpanInYears` is somewhat accurate)

# Auto Part Registry
WearAndTear uses something I call AutoPartRegistry, to automatically add the above behaviors to blocks based on conditions (and the template configuration in the config).

This means that as long as your modded block fulfills the requirements it will naturally become affected by WearAndTear. If you want to customize the WearAndTear configuration of your block or get the AutoPartRegistry to scan your block despite it not being a mechanical block then you need to do the following:

1. Add the `wearandtear:PartController` behavior.

Which accepts 2 special boolean fields:

* `MergeWithAutoRegistry`: If set to `true` this block will be scanned by the AutoPartRegistry and the existing behaviors will be merged onto it (this means you can overwrite part of the behavior properties).
* `OnlyMergeIfNormallyAutoReg`: If set to `true` this behavior will only ever merge with AutoPartRegistry if the block fulfilled the requirements for AutoPartRegistry.

2. Add the part behaviors you want.
## Example:

```json5
{
  "file": "expandedmolds:blocktypes/clay/mold/platemold.json",
  "op": "addmerge",
  "path": "/entityBehaviorsByType/platemold-*",
  "value": [
    {
      "Name": "wearandtear:PartController",
      "Properties": {
        "MergeWithAutoRegistry": true,
        "OnlyMergeIfNormallyAutoReg": true //Makes it so it won't register if you disable WearAndTear on Molds
      }
    },
    {
      "Name": "wearandtear:MoldPart",
      "Properties": { //Overwrite the durability usage
        "MinDurabilityUsage": 0.06,
        "MaxDurabilityUsage": 0.10
      }
    }
  ],
  "dependsOn": [
    { "modid": "wearandtear" },
    { "modid": "expandedmolds" }
  ]
}
```