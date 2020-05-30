What is likely the most notable part of this mod, is also fairly complicated... so this one you'll really need to pay attention to the details. 

This is not like RimWorld's normal verb or weapon mechanics. Cannons are not only intertwined with your vehicle, but also with each other. Things like mounted MG's on the top of a Tank's main turret are possible through solely XML, and the only limit is how much work and imagination you want to put into it.

Another thing that needs to be stated is that **just because you are making a cannon, does not mean you need to add the cannon directly.** You may allow cannons to be added through the upgrade tree. You will still need to include this CompProperties to your Vehicle ThingDef, but it does not need to be filled if the user will upgrade / purchase cannons later on. The cannons can be specified in the [Upgrade Tree](https://github.com/SmashPhil/Vehicles/wiki/Upgrade-Tree).

If you're familiar with C# or want to look at the inner workings, feel free to take a look. These specific files are what make cannons work. 
[CompCannons](https://github.com/SmashPhil/Vehicles/blob/master/Source/RimShips/CompCannons.cs)  
[CompProperties_Cannons](https://github.com/SmashPhil/Vehicles/blob/master/Source/RimShips/CompProperties_Cannons.cs)  
[CannonDef](https://github.com/SmashPhil/Vehicles/blob/master/Source/RimShips/CannonDef.cs)  
[CannonHandler](https://github.com/SmashPhil/Vehicles/blob/master/Source/RimShips/CannonHandler.cs)  
[CommandTargeter](https://github.com/SmashPhil/Vehicles/blob/master/Source/RimShips/Command_TargeterCooldownAction.cs)  
[CannonTargeter](https://github.com/SmashPhil/Vehicles/blob/master/Source/RimShips/CannonTargeter.cs)  

Despite there being half a dozen files dedicated to cannons and their inner workings, you actually only need 2 specific things in order to create them. You need a CannonHandler and a CannonDef. The rest is taken care of for you.

# Cannon Def  
The first thing we need to create is the CannonDef, which is a def including the values that will be the same for every single instance of this cannon whether it is applied on different vehicles or in different upgrades. Think of it as a blueprint, just like the other defs in RimWorld.

```xml
<Vehicles.CannonDef>
        <!-- defName and label just like in vanilla rimworld -->
	<defName></defName>
	<label></label>

        <!-- Type targeting -->
        <!-- Static, Rotatable -->
	<weaponType>Rotatable</weaponType>
        <!-- Port, Starboard, Bow, Stern, Turret -->
        <!-- The first 4 are for boats only -->
	<weaponLocation>Turret</weaponLocation>
        <!-- Mote to be spawned upon firing (with velocity) -->
	<moteCannon>Mote_CannonSmoke</moteCannon>
        <moteSpeedThrown>2</moteSpeedThrown>
        <!-- Mote to be spawned upon firing -->
	<moteFlash>Mote_CannonFlash</moteFlash>
        <!-- Sound upon firing -->
	<cannonSound>Explosion_PirateCannon</cannonSound>
        <!-- Default projectile (only applicable if not requiring shells / ammunition) -->
	<projectile>MarkX_MkXA</projectile>
        <!-- ticks between each individual shot -->
	<baseTicksBetweenShots>20</baseTicksBetweenShots>
        <!-- number of shots per volley -->
	<numberOfShots>1</numberOfShots>
        <!-- cooldown after firing -->
	<cooldownTimer>1</cooldownTimer>
        <!-- warmup time when preparing to fire / aiming down sights -->
	<warmUpTimer>2</warmUpTimer>
        <!-- number of shells able to store (Either shells / ammo loaded, or bullet capacity like vanilla turrets)-->
	<magazineCapacity>1</magazineCapacity>
		
        <!-- snap cannon's rotation to target or rotate to target -->
	<autoSnapTargeting>false</autoSnapTargeting> <!-- true / false -->
        <!-- speed at which the cannon rotates -->
	<rotationSpeed>0.5</rotationSpeed>
		
        <!-- Description applied to the gizmo associated with this cannon -->
	<gizmoDescription>Select Target.\n\nFire for effect</gizmoDescription>
        <!-- Icon given to the gizmo associated with this cannon -->
	<gizmoIconTexPath></gizmoIconTexPath>
	
        <!-- Graphics for this cannon -->
	<graphicData>
		<texPath></texPath>
                <!-- Either use Graphic_Single or this custom animation class. More info down below -->
		<graphicClass>Vehicles.Graphic_Animate</graphicClass> 
		<drawSize></drawSize>
	</graphicData>
		
        <!-- Boats Specific and only applicable to broadside cannons. See below for more info, otherwise skip ahead -->
        <centerPoints></centerPoints>
        <cannonsPerPoint></cannonsPerPoint>
        <splitCannonGroups>false</splitCannonGroups>
     
        <spacing></spacing>
        <offset></offset>
        <!-- ------------------------------------------------------------------------ -->

        <!-- Texture of base plate (optional) -->
	<baseCannonTexPath/>

        <!-- ThingDefs that are allowed to be used as ammo (like shells) These ThingDefs must contain a projectile. -->
        <!-- If this list is empty, the cannon will not need ammo to fire, and will use the default projectile. -->
        <!-- If this list is not empty, the default projectile does not need to be included -->
	<ammoAllowed>
                 <li></li>
                 <li></li>
                 ...
        <ammoAllowed>
		
        <!-- Offset from cannons 0,0 location where the projectile will be fired from (useful for cannons with barrels) -->
        <!-- Specifically this offsets it vertically from the cannon (north) but is relative to the cannon's 
             rotation -->
	<projectileOffset>3</projectileOffset>
        <!-- Offsets the projectile horizontally. Useful for multibarrel cannons like a battleship's 12 inch cannons -->
        <!-- Each item specifies the shot's offset. If less items are given than the numberOfShots, it will wrap back to 
        the beginning of the list as if it were firing from the same offset again -->
        <projectileShifting>
                   <li></li>
                   <li></li>
        </projectileShifting>

        <!-- projectile's hitflags when released from barrel -->
        <!-- All (intercepted by buildings and cover), None, IntendedTarget (travels over mountains like mortars) -->
	<hitFlags>IntendedTarget</hitFlags>
        <!-- spread of projectiles when fired -->
	<spreadRadius>1</spreadRadius>
        <!-- minimum range to be able to target / fire at -->
	<minRange>0</minRange>
        <!-- maximum range the cannon can target / fire at -->
        <maxRange>-1</maxRange> <!-- Anything below 0 means infinite range (like mortars) -->
</Vehicles.CannonDef>
```

Now I know this seems like a lot... but a good portion of these do not need to be included, or are only needed if another field is not used (like ammoAllowed and defaultProjectile). You also only need to do this once for each cannon, so there's also that.

## Cannon Handler

