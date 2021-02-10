**Will there be support for hybrids such as Amphibious Vehicles?**  
At this moment, no. But the goal of custom pathing is to allow such a thing to happen. The way RimWorld's pathing is set up is tricky, unless I do cell based pathing and not region based pathing it wouldn't be possible but we'll see. I would like to add such a mechanic.

**Submersible Vehicles?**  
That'd entail a new comp class and dive mechanics, so maybe later.

**Is carrying and towing Vehicles possible?**  
No and no.

**Is drunk driving implemented?**  
Seek help

**Will there be pre-industrial vehicles like carts and wagons?**  
I'd like to add at least 1 medieval era vehicle like a wagon so I can display how to render pawns outside vehicles (which is a feature I will be adding). I'll have to bug Oskar for the texture otherwise this is something you'll most likely see in add-on mods.

**Unmanned Vehicles**  
Yea, still needs some work and will also need to be player controlled (apart from cannon targeting).. but yes it's a thing.

**Will there be a playable Vehicular race?**  
No.

**Will there be man portable vehicles?**  
Yes. This is what I'd like to do with the rowboat at the very least. I still need to create the mechanics for it though.

**Are there limited traverse angle weapons? (for example only being able to fire forwards)**  
Yes, in the CannonHandler there is an `angle` field for specifying restricted angles in which the weapon can rotate. I'll also be adding in a mechanic in which the cannon will not allow rotating and only fire at a specific angle (will replace broadside cannons)

**Do vehicles have their own health system to specify varying levels of health and armor?**  
They will soon. During beta#2 I will be creating the health system from scratch so it's more tailored to vehicles and not RimWorld's vanilla health system.

**Can I run over my enemies with my car?**  
Yes, and I encourage it. It's a lot of fun.

**How does vehicle ammunition work?**  
Ammunition is pulled from the vehicles inventory. Loading the cargo onto the vehicle will allow it to be picked up by the cannons, so reloading the cannons will directly pull from the inventory.

**How does damage work for flying vehicles?**  
On the ground they behave like normal vehicles (whether movement is enabled or not). In the air they will be targetable by surface to air weapons and damage will be applied in the same way as ground vehicles. I still need to design the mechanics for surface to air turrets however.

**How does AoE affect vehicles?**  
The goal is to have direct explosions cause significantly more damage to the vehicle than an explosion not occurring on top of the vehicle, but this still needs to be changed. As of right now all types of explosions will do the same damage (in terms of whether the shell explodes directly on it or if the explosion radius just touches the vehicle). This however will be changed.

**Will there be exclusive upgrade trees where you pick between 2 upgrades?**  
Yes, this is implemented currently for the Tank but is able to be expanded upon further for other modders. (Preventing certain branches of the UpgradeTree when a specific upgrade node is applied, picking between 2 cannon upgrades, etc.)

**Do pawns fulfill needs like rest and hunger while inside vehicles?**  
Yes, both loading into the map and on the world map in caravans.

**Are there electric type vehicles?**  
Of course. Gotta be environmentally friendly after all.

**CE Compatibility? Multiplayer Compatibility?**  
Yes to both (upon full release)

**Can standard small arms shoot at aircraft? Will there be a distinction for low flying / high flying aircraft?**  
I'm still conceptualizing how I'll be doing anti-air defenses so I don't have an answer for that yet. Closest I can give you is that there will indeed by an altitude bar which will affect how likely you are to be shot by specific turrets. I'll likely set some default value for turrets on the ground for something really really low. Pawns shooting with small arms fire is a tougher thing to implement cause there's really no way to target skyfallers... but we'll see.

**Will there be upgrades for visual modifications?**  
Yes, alongside other upgrades, the base upgrade node class will have an option to add a texture that will be layered with the vehicle when rendered. This still needs to be implemented however.

**Will there be native multi-turret support?**  
Yes, you can add unlimited number of cannons to your vehicle

**What will happen to my pawns inside the vehicle when it's destroyed?**  
When the health system is implemented, there will be corresponding seat "parts" that represent where the pawn is. That pawn will take damage when the seat takes damage. Your pawn will be dead long before the vehicle ends up destroyed, I promise you that.

**Will other Factions make use of Vehicles?**  
Yes, vehicles will show up in all kinds of areas including raids, trade caravans, and base defenses.