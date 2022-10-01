### **When will this mod be released? Is there a timeline, estimate, roadmap, etc.**  
No. I do not give estimates for when the mod will be finished.  I don't like the pressure from people constantly asking about when they can expect me to finish.  I work on this in my free time and I'll get to it when I can. 

### **Does the Vehicle Framework have ________ feature? Will the Vehicle Framework have ________ feature?**  
I don't know... you tell me. You can download and check out the framework :) I also have a [google doc](https://docs.google.com/document/d/1UlM6GxBXs08PYxNYIxL3wJ94MOSRpS2C4V_DQDcHKsQ) for modders, as well as another [google doc](https://docs.google.com/document/d/1YKcmRb5ETLfc7-0K1B00aN864xDK1THL46FdnkdmOfg) for players.  If you don't see it in-game, it's not on the google doc, and it's not on [Trello](https://trello.com/b/n1xic1hh/vehicles), then you can assume it is not available nor is it planned.

### **Why are there no vehicles? Will there be ________ vehicle?**
This is a framework, not a content mod.  There aren't ANY vehicles in the framework, nor will there be in the future.

### **Can vehicles move around? Can I take them on caravans?**  
Of course. If it were just a reskin of transport pods like SRTS, or basic pawns like the recent vehicle mods, I wouldn't have put so much effort into it over the last couple years. These are full fledged vehicles with custom mechanics.

### **Can colonists use vehicles to get around faster on the map?**  
Not from AI behavior, no. While the vehicles are usable, colonists won't use them to goto locations quicker (without the player telling them as much).  They're mostly for caravan usage or combat.  Will this be implemented in the future? Maybe, we'll have to see.

### **Will other Factions make use of Vehicles?**  
Yes, vehicles will show up in all kinds of areas including raids, trade caravans, and base defenses. This is the last thing that will be implemented but vehicle generation for NPCs has already been completed and AI behavior for turrets is also already done. So **not right now** ... but it is planned.

Vehicles will not have their own unique raids or traders. They will be injected into existing incidents to replace overwhelming numbers (helps reduce lag) and give a bit more variety to the game.  The part that needs to be done is how the vehicles will path, what priorities they will have, and how the raiders' AI should be changed for ground troops.

### **Trains?**  
I won't be implementing trains.  I'm sure it wouldn't be that hard for some other modder to do. I've made the (open) source code fairly accessible to other modders.

### **Will shuttles be able to fight on the world map (aka dogfights)?**  
Not yet.  It would be cool but it's just something way out of scope for what vehicles should be adding.  Maybe later.

### **Will shuttles be able to bomb or strafe like in SRTS?**  
At some point in the future, yes.  After I've finished adding raider / trader AI for using vehicles, I will begin working on bombing and strafing runs as well as giving raiders the capabilities of using them against your base before a raid.  Some ideas I've also had to go alongside bombing and strafing are:
* Air lifts (drop cargo over a map without having to land)
* Paratroopers (drop pawns over a map without having to land, animation may be parachute style, or even drop pods ODST style)
* Missiles for the local and world maps.

### **Can Pawns shoot their weapons from vehicles?**  
No. And I'm not interested in adding this right now.  It's not as easy to implement properly as you'd think considering the AI would also have to take this into account, rendering on top of the vehicle would look janky, and it would be really difficult to balance.

### **Unmanned Vehicles**  
Yes, although "unmanned" and "AI controlled" are not the same. Unmanned vehicles will be **player** controlled but won't require colonists to fill up certain roles in order to drive. You'll still need to give them orders though.

### **Are there limited traverse angle weapons? (for example only being able to fire forwards)**  
Yes, for vehicle turrets there is a field for specifying restricted angles in which the weapon can rotate. On top of this you can also set your turret to "static" which will not allow targeting and just fire off the turret in whatever direction it is pointed in (you can set the default angle of which it is pointing relative to North).  

Just to brag a little bit more, you can even attach turrets to other "parent" turrets which will still enforce the restricted angles. This is how the mounted machine guns work for the Tank.  The turrets rotate with the main turret but are still restricted by a 45 degree cone in whatever direction the main turret (and vehicle) is facing.

### **Can I run over enemies with my car?**  
There is a ThingComp for such a thing, but I don't recommend using it.  Some vehicles are just too fast for pawns to be able to get out of the way, and it may end up running over everything in its path.  Friendly fire is on? Great you just killed 2 colonists and your chihuahua while trying to leave the map for a caravan.  Friendly fire is off? You no longer have any challenge while you mow down raiders in droves with a Volkswagen.

### **How does _________ feature work?**  
Read the google doc.  If it's not yet on the [google doc](https://docs.google.com/document/d/1UlM6GxBXs08PYxNYIxL3wJ94MOSRpS2C4V_DQDcHKsQ), bug me about it on my discord server.

### **How does damage work for Aerial Vehicles?**  
On the ground they behave like normal vehicles (whether movement is enabled or not). In the air they will be targetable by surface to air weapons and damage will be applied in the same way as ground vehicles. If your vehicle's health does not allow for flight it will start to descend. If it falls below a certain altitude it initiates a crash landing event on the world map.  Colonists inside vehicles can also take damage so be mindful of flying too close to enemy settlements.

### **How does AoE affect vehicles?**  
The goal is to have direct explosions cause significantly more damage to the vehicle than an explosion not occurring on top of the vehicle, but this still needs to be changed. As of right now all types of explosions will do the same damage (in terms of whether the shell explodes directly on it or if the explosion radius just touches the vehicle). 

### **Can vehicles be modular?**  
That's part of the upgrade system I created, but it is disabled at this time until I can fix some of the bugs in it.  I'm 1 man working on this thing, so in order to not spend an eternity on the mod, I've had to save certain features for later.  Once raiders / traders and aerial vehicle combat are done, I'll finish off the upgrade system.  It's pretty much done but I need to spend a bit of time cleaning up the UI and fixing a few bugs.

### **Will there be upgrades for visual modifications?**  
Yes, alongside other upgrades, the base upgrade node class will have an option to add a texture that will be layered with the vehicle when rendered.

### **Do pawns fulfill needs like rest and hunger while inside vehicles?**  
Yes for both in local maps and on the world map.

### **CE Compatibility? Multiplayer Compatibility?**  
I intend to make this mod CE compatible before I release it. Multiplayer is another story entirely since this is such a big project and I just know there will be tons of potential areas in the code that could cause dsyncs.. but I will look into it. 

### **Can standard small arms shoot at aircraft? Will there be a distinction for low flying / high flying aircraft?**  
I'm still conceptualizing how I'll be doing anti-air defenses so I don't have an answer for that yet. Targeting for pawns and skyfallers is tricky since skyfallers don't *technically* have hitboxes and their actual in-map position is static at whatever position they're supposed to end at.  Likely the answer is no... but you still have anti air defenses so I don't think it's a big deal.

### **Will there be native multi-turret support?**  
Yes, you can add an unlimited number of turrets to your vehicle (as a modder). As a player you're restricted to whatever turrets are available for that vehicle.

### **What will happen to my pawns inside the vehicle when it's destroyed?**  
There are "roles" for each vehicle that represent where the pawn is and what their job is. That pawn will take damage when the seat takes damage. Your pawn will be dead long before the vehicle ends up destroyed, I promise you that. If for some reason they are still alive and the vehicle's health for the main Body reaches 0, the entire vehicle will disintegrate into a fraction of the materials it cost to build it. (All surviving pawns, corpses, and inventory items will be ejected just before this happens) 