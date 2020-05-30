What is likely the most notable part of this mod, is also fairly complicated... so this one you'll really need to pay attention to the details. 

This is not like RimWorld's normal verb or weapon mechanics. Cannons are not only intertwined with your vehicle, but also with each other. Things like mounted MG's on the top of a Tank's main turret are possible through solely XML, and the only limit is how much work and imagination you want to put into it.

If you're familiar with C# or want to look at the inner workings, feel free to take a look. These specific files are what make cannons work.
[CompCannons](https://github.com/SmashPhil/Vehicles/blob/master/Source/RimShips/CompCannons.cs)
[CompProperties_Cannons](https://github.com/SmashPhil/Vehicles/blob/master/Source/RimShips/CompProperties_Cannons.cs)
[CannonDef](https://github.com/SmashPhil/Vehicles/blob/master/Source/RimShips/CannonDef.cs)
[CannonHandler](https://github.com/SmashPhil/Vehicles/blob/master/Source/RimShips/CannonHandler.cs)
[CommandTargeter](https://github.com/SmashPhil/Vehicles/blob/master/Source/RimShips/Command_TargeterCooldownAction.cs)
[CannonTargeter](https://github.com/SmashPhil/Vehicles/blob/master/Source/RimShips/CannonTargeter.cs)