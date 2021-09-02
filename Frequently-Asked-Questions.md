### **When will this mod be released? Is there a timeline, estimate, roadmap, etc.**  
No. I do not give estimates for when the mod will be finished.  I don't like the pressure from people constantly asking about when they can expect me to finish.  I work on this in my free time and I'll get to it when I can.  That being said, I'm hoping to release it sometime in November.

### **Does the Vehicle Framework have ________ feature?**  
I don't know... you tell me. I have a beta out there. Give it a download and see for yourself. If I answered every single question of this type, I'd never have time to work on it.

### **Will the Vehicle Framework have ________ feature?**  
If it's not on Trello, then likely the answer is no. There are some features which are out of scope for what I want the vehicle framework to do, and other features that are just something I don't want to implement for the amount of work it would take.  That isn't to say they couldn't eventually make it on the todo list, but as far as current plans go: If it's not on trello, it's not planned.

### **Can vehicles move around? Can I take them on caravans?**  
Yes. That's the whole point of the framework. If it were just a reskin of transport pods like SRTS, or weird looking pawns like the recent vehicle mods, I wouldn't be hyping it up as much :)

### **Can colonists use vehicles to get around faster on the map?**  
Not from AI behavior, no. While the vehicles are usable, colonists won't use them to goto locations quicker (without the player telling them as much).  They're mostly for caravan usage or combat.

### **Will other Factions make use of Vehicles?**  
Yes, vehicles will show up in all kinds of areas including raids, trade caravans, and base defenses. This is the last thing that will be implemented but vehicle generation for AI has already been completed and AI behavior for turrets is also already done. 

Vehicles will not have their own unique raids or traders. They will be injected into existing incidents to replace overwhelming numbers (helps reduce lag) and give a bit more variety to the game.  The part that needs to be done is how the vehicles will path, what priorities they will have, and how the raiders' AI should be changed for ground troops.  Injecting vehicles into pawn generation for raids and how to spawn them has already been completed.

### **Trains?**  
I won't be implementing trains at this time. This is a highly requested feature so maybe in the future I will add some but for the initial release there will not be trains.

### **Will shuttles be able to fight on the world map (aka dogfights)?**  
Not at this time. It's a feature I'd love to add eventually but it's too much work and too niche for the framework's initial release. Someday though!

### **Will shuttles be able to bomb like in SRTS?**  
Yes, they will be able to perform strafing runs as well.  Same rules apply between SRTS bomb runs and the bomb runs I plan to remake in the framework.

### **Can Pawns shoot their weapons from vehicles?**  
No. And I'm not interested in adding this right now.  It's not as easy to implement as you'd think without it looking really weird.

### **Is carrying and towing vehicles possible?**  
Yes and no. Vehicles interacting with other vehicles like towing is not something that could be done in RimWorld without it looking really off due to the perspective.  Carrying them on the _World Map_ however (like the rowboat) is something I'd like to implement someday. It's low priority so look out for it in the update logs.

### **Unmanned Vehicles**  
Yes, although "unmanned" and "AI controlled" are not the same. Unmanned vehicles will be **player** controlled but won't require colonists to fill up certain roles in order to drive.

### **Are there limited traverse angle weapons? (for example only being able to fire forwards)**  
Yes, for vehicle turrets there is an `angle` field for specifying restricted angles in which the weapon can rotate. On top of this you can also set your turret to "static" which will not allow targeting and just fire off the turret in whatever direction it is pointed in (you can set the default angle of which it is pointing relative to North).  

Just to brag a little bit more, you can even attach turrets to other "parent" turrets which will still enforce the restricted angles. This is how the mounted machine guns work for the Tank.  The turrets rotate with the main turret but are still restricted by a 45 degree cone in whatever direction the main turret is facing.

### **Can I run over my enemies with my car?**  
Yes, and I encourage it. It's a lot of fun.

### **How does vehicle ammunition work?**  
Ammunition is pulled from the vehicles inventory. Loading the cargo onto the vehicle will allow it to be picked up by the turrets, so reloading the turrets will directly pull from the inventory.

### **How does damage work for Aerial Vehicles?**  
On the ground they behave like normal vehicles (whether movement is enabled or not). In the air they will be targetable by surface to air weapons and damage will be applied in the same way as ground vehicles. If your vehicle's health does not allow for flight it will start to descend. If it falls below a certain altitude it initiates a crash landing event on the world map.  Colonists inside vehicles can also take damage so be mindful of flying too close to enemy settlements.

### **How does AoE affect vehicles?**  
The goal is to have direct explosions cause significantly more damage to the vehicle than an explosion not occurring on top of the vehicle, but this still needs to be changed. As of right now all types of explosions will do the same damage (in terms of whether the shell explodes directly on it or if the explosion radius just touches the vehicle). 

### **Will there be exclusive upgrade trees where you pick between 2 upgrades?**  
Yes, this is implemented currently for the Tank but is able to be expanded upon further. (Preventing certain branches of the UpgradeTree when a specific upgrade node is applied, picking between 2 upgrades, etc.)

### **Do pawns fulfill needs like rest and hunger while inside vehicles?**  
Yes for both in local maps and on the world map.

### **CE Compatibility? Multiplayer Compatibility?**  
I intend to make this mod CE compatible before I release it. Multiplayer is another story entirely since this is such a big project and I just know there will be tons of potential areas in the code that could cause dsyncs.. but I will look into it. 

### **Can standard small arms shoot at aircraft? Will there be a distinction for low flying / high flying aircraft?**  
I'm still conceptualizing how I'll be doing anti-air defenses so I don't have an answer for that yet. Targeting for pawns and skyfallers is tricky since skyfallers don't *technically* have hitboxes and their actual in-map position is static at whatever position they're supposed to end at.  Likely the answer is no... but you still have anti air defenses so I don't think it's a big deal.

### **Will there be upgrades for visual modifications?**  
Yes, alongside other upgrades, the base upgrade node class will have an option to add a texture that will be layered with the vehicle when rendered.

### **Will there be native multi-turret support?**  
Yes, you can add an unlimited number of turrets to your vehicle (as a modder). As a player you're restricted to whatever turrets are available for that vehicle.

### **What will happen to my pawns inside the vehicle when it's destroyed?**  
There are "roles" for each vehicle that represent where the pawn is and what their job is. That pawn will take damage when the seat takes damage. Your pawn will be dead long before the vehicle ends up destroyed, I promise you that. If for some reason they are still alive and the vehicle's health for the main Body reaches 0, the entire vehicle will disintegrate into a fraction of the materials it cost to build it. (All surviving pawns, corpses, and inventory items will be ejected just before this happens) 