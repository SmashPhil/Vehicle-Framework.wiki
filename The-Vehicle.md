So what makes a vehicle, a **vehicle**.

It all boils down to 3 things. The Buildable, the Vehicle ThingDef, and the Vehicle Pawn.

Before we start I need to point out that in the XML code blocks, anything that is not explicitly stated as being optional, is mandatory. Whatever values are already filled in are the default values should you decide to not include that field.

# Buildable

To start, you're going to want to make a new XML file and inherit the VehicleBaseBuildable parent.
I've pasted below the essentials for what you'll want to include. 

```xml
<ThingDef ParentName="VehicleBaseBuildable">
        <defName></defName>
        <label></label>
        <description></description>
        <graphicData>
	        <texPath></texPath>
	        <graphicClass></graphicClass>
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
                        <!-- Vehicle's PawnKindDef -->
		        <thingToSpawn></thingToSpawn>
                        <!-- Sound to play when building finishes (optional) -->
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

Generally speaking, you'll also want the size and draw size to be the same as your Vehicle PawnKindDef and ThingDef if you're also going to be using the same texture for the buildable and vehicle.

## Vehicle Pawn

This part is fairly straight forward, you're going to create the PawnKindDef and BodyDef parts that are normal for each pawn

```xml
<PawnKindDef>
	<defName></defName>
	<label></label>
	<defaultFactionType>PlayerColony</defaultFactionType>
	<aiAvoidCover>false</aiAvoidCover>
	<race>VehicleDefName</race> <!-- The defName of your Vehicle ThingDef (down below) goes here -->
	<backstoryCategories></backstoryCategories>
	<combatPower></combatPower> <!-- This is used for raids, so keep balance in mind with this one -->
	<lifeStages>
		<li>
			<bodyGraphicData>
				<texPath></texPath> <!-- should be same texpath as the buildable -->
                                <!-- 
                                I recommend using this custom graphic class, so you can explicitly say what textures
                                are to be used for each diagonal direction of travel. If you use Graphic_Multi, the 
                                vehicle will use East and West for diagonal travel. The suffixes for the 8 textures are:
                                _north, _east, _south, _west, _northEast, _southEast, _southWest, _northWest. It is also 
                                important you face the diagonal textures east / west as they will be rotated 45 degrees  
                                in the game. Look at the Tank vehicle for an example.
                                -->
				<graphicClass>Vehicles.Graphic_OmniDirectional</graphicClass>
				<drawSize></drawSize>
				<shaderType></shaderType>
				<color></color> <!-- Vehicles can have masks -->
				<shadowData>
					<volume></volume>
				</shadowData>
			</bodyGraphicData>
		</li>
	</lifeStages>
</PawnKindDef>

<BodyPartDef>
	<defName></defName>
	<label></label>
	<hitPoints></hitPoints>
	<skinCovered>false</skinCovered>
	<solid>true</solid>
	<bleedRate>0</bleedRate>
	<alive>false</alive>
	<frostbiteVulnerability>0.01</frostbiteVulnerability> <!-- required to have some frostbite vulnerability -->
	<tags>
		<li></li>
	</tags>
</BodyPartDef>

<BodyDef>
	<defName></defName>
	<label></label>
	<corePart>
		<def></def>
		<height></height>
		<depth></depth>
		<groups>
			<li></li>
		</groups>
		<parts>
			<li>
				<def></def>
				<coverage></coverage>
			</li>
		</parts>
	</corePart>
</BodyDef>
```

## Vehicle ThingDef
Here we will put together the necessary components to make the vehicle pawn work properly. The basic set up is as follows.

```xml
<ThingDef ParentName="BaseVehiclePawn">
	<defName>VehicleDefName</defName>
	<label></label>
	<description></description>
		
	<statBases>
		<MoveSpeed></MoveSpeed> <!-- Default movement speed -->
		<Mass></Mass>
		<MarketValue></MarketValue>
		<Flammability></Flammability>
	</statBases>
		
	<size></size>

	<race>
		<thinkTreeMain>VehicleThinkTree_Simple</thinkTreeMain>
		<thinkTreeConstant>VehicleThinkTree_SimpleConstant</thinkTreeConstant>
		<intelligence>ToolUser</intelligence>
		<fleshType></fleshType> <!-- MetalVehicle, WoodVehicle, SpacerVehicle (only affects damage displayed) -->
		<needsRest>false</needsRest>
		<hasGenders>false</hasGenders>
		<foodType>None</foodType>

		<body></body>
		<baseBodySize></baseBodySize>
		<baseHealthScale></baseHealthScale>
		<lifeStageAges>
			<li>
                                <!-- For this part you can just use MechanoidFullyFormed, which is actually just the 
                                     default for any mechanoids because they do not grow. Same applies 
                                     here, no need to make a custom one unless your vehicle is supposed to grow. -->
				<def>MechanoidFullyFormed</def>
				<minAge>0</minAge>
				<soundWounded></soundWounded>
				<soundDeath></soundDeath>
			</li>
		</lifeStageAges>
	</race>

	<comps>	
		<li Class = "Vehicles.CompProperties_Vehicle">
                        <!-- Will down the pawn instead of spawning the buildable -->
			<downable>false</downable> 
                        <!-- wiggles like an animal if downable -->
			<movesWhenDowned>false</movesWhenDowned> 
                        <!-- How many ticks each repair point takes -->
			<ticksBetweenRepair>250</ticksBetweenRepair> 
                        <!-- Prompt / Allow player to name their vehicle -->
                        <nameable>true</nameable>
                        
                        <!-- Offset the selection brackets for when your vehicle is not exactly centered 
                        eg. the galleon needed this due to the way its texture was set up. A properly aligned
                        texture makes this (optional).
                        -->
                        <hitboxOffsetX>0.0</hitboxOffsetX>
			<hitboxOffsetZ>0.0</hitboxOffsetZ>


                        <!-- Boats Only -->
                        <wakeMultiplier>1.6</wakeMultiplier> <!-- Size of waves -->
			<wakeSpeed>1.6</wakeSpeed> <!-- Speed of waves -->
	         	<riverTraversability>HugeRiver</riverTraversability> <!-- Smallest allowed river -->
                        <fishing>false</fishing> <!-- Fishing capable? true / false -->
                        <!-- ---------- -->
                        
                        <!-- Custom damage received from weapon categories (optional) Default: Melee: 1%, Ranged: 10%, Explosive: 1000% -->
                        <vehicleDamageMultipliers>(0.01, 0.1, 10)</vehicleDamageMultipliers>

                        <!-- Number of colonists allowed to work on the vehicle for the specific job (optional) -->
                        <!-- input: (job defName, # of max workers) -->
                        <vehicleJobLimitations>
                               <li>(UpgradeVehicle,3)</li>
                               <li>(RepairShip,2)</li>
                               <li>(LoadUpgradeMaterials,2)</li>
                        </vehicleJobLimitations>

                        <!-- Restrictions on Vehicle Movement permissions -->
                        <!-- NotAllowed, DriverNeeded, NoDriverNeeded -->
                        <vehicleMovementPermissions>DriverNeeded</vehicleMovementPermissions>

                        <!-- Vehicle's source of power. Used for needs tracker and misc. mechanics -->
                        <!-- Manual, WindPowered, Steam, Fuel, Nuclear, Archotech -->
			<vehiclePowerType>Fuel</vehiclePowerType> 

                        <!-- Categories for raids and events -->
                        <!-- Misc, Transport, Trader, Combat, Hybrid -->
			<vehicleCategory>Misc</vehicleCategory>

                        <!-- Vehicle's Tech level. Used again for raids and events -->
                        <!-- Undefined, Animal, Neolithic, Medieval, Industrial, Spacer, Ultra, Archotech -->
			<vehicleTech>Industrial</vehicleTech>

                        <!-- Type of Vehicle -->
                        <!-- Sea, Land -->
			<vehicleType>Land</vehicleType>
			
			<!-- Buildable defName -->
			<buildDef></buildDef>
			
			<!-- Base stats -->
			<armor>1</armor> <!-- Default armor points of vehicle -->
			<cargoCapacity>200</cargoCapacity> <!-- Carry weight for vehicles -->

                        <!-- Health Labels -->
			<healthLabel_Healthy>Operational</healthLabel_Healthy>
			<healthLabel_Injured>Needs Repairs</healthLabel_Injured>
                        <!-- should never get to these two unless you allow the vehicle to be downed -->
			<healthLabel_Immobile>Inoperable</healthLabel_Immobile>
			<healthLabel_Dead>Broken Down</healthLabel_Dead>

                        <!-- For those that don't want diagonal rotation when moving diagonally -->
                        <diagonalRotation>true</diagonalRotation> <!-- true / false -->

                        <!-- Targeted by manhunter animals -->
                        <manhunterTargetsVehicle>false</manhunterTargetsVehicle> <!-- true / false -->

                        <!-- Icon displayed in caravan formation screen -->
                        <iconTexPath>UI/DefaultVehicleIcon</iconTexPath>
                        <!-- Use Vehicle Thing icon instead of cached texture from iconTexPath -->
                        <generateThingIcon>true</generateThingIcon>


                        <!-- CUSTOM PATHING COSTS (ALL ARE OPTIONAL)-->
                        <!-- Ex: 
                             <customCost>
                                      <key>DefNameGoesHere</key>
                                      <value>cost goes here</key>
                             </customCost>
                        -->

                        <!-- Custom Terrain Costs (key: TerrainDef, value: whole number)-->
                        <customTerrainCosts></customTerrainCosts>

                        <!-- Custom Thing Costs (key: ThingDef, value: whole number) (currently disabled) -->
                        <customThingCosts></customThingCosts>

                        <!-- Custom Biome Costs (key: BiomeDef, value: decimals allowed) -->
                        <customBiomeCosts></customBiomeCosts>

                        <!-- Custom Hill Costs (key: Hilliness, value: decimals allowed) 
                             Hilliness: {Flat, SmallHills, LargeHills, Mountainous, Impassable} -->
                        <customHillinessCosts></customHillinessCosts>

                        <!-- Custom Road Costs (key: RoadDef, value: decimals allowed) -->
                        <customRoadCosts></customRoadCosts>

                        <!-- Winter Pathing cost -->
                        <winterPathCostMultiplier>1</winterPathCostMultiplier>

                        <!-- World Speed multiplier -->
                        <worldSpeedMultiplier>1</worldSpeedMultiplier>

                        <!-- Available roles inside the vehicle. -->
                        <!-- These are just examples, you'll want to add your own. These are not optional -->	
			<roles>
				<li>
                                        <!-- Label shown in ITab -->
					<label>Driver</label> 
                                        <!-- What it unlocks -->
                                        <!-- 
                                         None, Cannon, Turret, Movement 
                                         Note: If you choose Cannon, you will need to include the attachableKey(s) from
                                               whichever cannon(s) is being unlocked
                                        -->
					<handlingType>Movement</handlingType> 
					<slots>1</slots> <!-- Total slots -->
                                        <!-- How many it takes to unlock the handlingType -->
					<slotsToOperate>1</slotsToOperate> 
				</li>
                                 <li>
					<label>ExampleCannon</label>
					<handlingType>Cannon</handlingType>
					<slotsToOperate>1</slotsToOperate>
                                        <slots>1</slots>
                                        <cannonIDs>
                                              <li>exampleCannon</li>
                                        </cannonIDs>
				</li>
				<li>
					<label>Passenger</label>
					<handlingType>None</handlingType>
					<slots>3</slots>
				</li>
			</roles>
		</li>
        </comps>
</ThingDef>
```

[Next Step](https://github.com/SmashPhil/Vehicles/wiki/Addons)