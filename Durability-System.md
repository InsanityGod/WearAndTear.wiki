WearAndTear uses a set of BlockEntityBehaviors to create a part based durability system for BlockEntities.

# Behaviors
## PartController
Behavior Code: `wearandtear:PartController`

This is behavior is required to use the durability system as it is what manages all the parts.

## Part
Behavior Code: `wearandtear:Part`

This is the base class that defines a part, any part with modified logic has to inherit from this.

Accepts: `PartProps`

## ProtectivePart & OptionalProtectivePart
Behavior Codes: `wearandtear:ProtectivePart` & `wearandtear:OptionalProtectivePart`

These are parts that provide bonuses to other parts.

Accepts: `ProtectivePartProps`

## ItemPart
Behavior Code: `N/A`

This is the base class for item parts (since pretty much all blocks handle their item differently...), for implementations see `HelveItemPart` & `PulverizerItemPart`.

## RepairItem
Behavior Code: `wearandtear:RepairItem`

This is the behavior that makes it so an item can repair a Part.

Accepts: `RepairItemProps`

# Properties
The main properties of a part are defined in `PartProps` but custom parts may accept extra properties, which can be found in the [`Config/Props`](https://github.com/InsanityGod/WearAndTear/tree/master/WearAndTear/Config/Props) folder.



