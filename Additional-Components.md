Because every vehicle type is generally unique and carries with it mechanics that might otherwise not be true for other vehicles, I've made a few additional CompProperties that can add new mechanics and items to the vehicle. This list will more than likely continue to grow. Keep in mind that none of these are required... they do add flavor, while others just add more realism.

# Fuel

```xml
<li Class="Vehicles.CompProperties_FueledTravel">
        <fuelType></fuelType> <!-- defName of ThingDef item for fuel eg. Chemfuel -->
	<fuelConsumptionRate></fuelConsumptionRate> <!-- base consumption rate. x/60000 per tick (same as vanilla) -->
	<fuelCapacity></fuelCapacity> <!-- capacity able to store -->
        <!-- Requirements for when fuel is to be taken -->
        <!-- Moving, Drafted, Always -->
	<fuelConsumptionCondition>Drafted</fuelConsumptionCondition>

        <!-- Optional fields (see below)-->
        <motesGenerated>
                <li></li>
                <li></li>
        </motesGenerated> <!-- see below for full struct -->
        <MoteDisplayed></MoteDisplayed> <!-- ThingDef of the mote -->
        <TicksToSpawnMote></TicksToSpawnMote> <!-- ticks per spawn of the mote -->
</li>
```
A small addition to the fueled travel CompProperty is the ability to generate motes while fuel is being spent. It can really be used for anything but the idea was for smoke / exhaust. Boats has some good examples with each of its fueled ships.

motesGenerated fields:
```csharp
        public float xOffset; //Offset from pawn's 0,0 position
        public float zOffset; //Offset from pawn's 0,0 position
        public int numTimesSpawned; //Number of times it is spawned per TicksToSpawnMote interval

        public bool windAffected; //Whether or not it is given velocity based on the map's wind vector
        public float moteThrownSpeed; //How fast it is thrown if given angle vector from wind or predeterminedAngleVector
        public float? predeterminedAngleVector; //strict angle to throw mote (eg. exhaust on cars)
```

example:
```xml
<motesGenerated>
	<li>
		<xOffset>0</xOffset>
		<zOffset>-0.1</zOffset>
		<numTimesSpawned>5</numTimesSpawned>
		<windAffected>true</windAffected>
	</li>
	<li>
		<xOffset>0</xOffset>
		<zOffset>1.55</zOffset>
		<numTimesSpawned>5</numTimesSpawned>
		<windAffected>true</windAffected>
	</li>
</motesGenerated>
				
<MoteDisplayed>Mote_ChimneySmoke</MoteDisplayed>
<TicksToSpawnMote>12</TicksToSpawnMote>
```