So what makes a vehicle, a **vehicle**.

It all boils down to 3 things. The Buildable, the Vehicle CompProperty, and the VehiclePawn.

# Buildable

To start, you're going to want to make a new XML file and inherit the BaseVehicle parent.
I've pasted below the essentials for what you'll want to include. 

```xml
<ThingDef ParentName="VehicleBase">
        <defName>testVehicleDefName</defName>
        <label></label>
        <description></description>
        <graphicData>
	        <texPath></texPath>
	        <graphicClass>Graphic_Single</graphicClass>
	        <drawSize></drawSize>
        </graphicData>
		
	<statBases>
		<MaxHitPoints></MaxHitPoints>
		<WorkToBuild></WorkToBuild>
		<Flammability></Flammability>
	</statBases>
	<size></size>
		
		
	<researchPrerequisites></researchPrerequisites>
	
	
	<costList></costList>
		
	<soundImpactDefault></soundImpactDefault>
		
	<modExtensions>
		<li Class="Vehicles.SpawnThingBuilt">
		        <thingToSpawn>YourVehiclesPawnKindDef</thingToSpawn>
		        <soundFinished></soundFinished>
	        </li>
	</modExtensions>
		
	<comps>
		<li Class="Vehicles.CompProperties_SavePawnReference"/>
	</comps>
</ThingDef>
```

The first required component is the modExtension `Vehicles.SpawnThingBuilt`. This will spawn the related **PawnKindDef** of your vehicle, as well as give you the option to play a SoundDef upon completion. The sound is optional.

The second component is _technically_ optional, but I highly recommend it. The comp class `Vehicles.CompProperties_SavePawnReference` will save your vehicle pawn upon death so that upon repairing the vehicle, it spawns the <ins>same exact version of the pawn when it died.</ins> Why is this important? Well if you want to include upgrades to your vehicle, are you going to want the vehicle to be a fresh build or retain these upgrades? Same thing applies to the naming of the vehicle.