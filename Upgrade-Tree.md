# Upgrade Tree
Another big part of this mod is the UpgradeTree. It's not only a creative way to customize your vehicles, but also a tool for modders to implement custom mechanics with a highly expansive UpgradeNode class. If you are familiar with C# and wish to add your own UpgradeNode types, it's actually very easy to do so. The C# section will be towards the bottom.

## Getting Started
The UpgradeNode so far comes in 2 types: StatUpgrades and CannonUpgrades. As long as you include all of the proper fields this comp class is very easy to fill in. I should warn however that creating each individual node on the tree takes anywhere from 15-20 lines in XML. This adds up very quickly as you need an UpgradeNode for each upgrade in the UpgradeTree. This can quickly snowball into hundreds of lines of XML. I recommend you break it down into categories so you can keep track of which upgrades you've done. Organization is key 👍 

I should also point out that in order to make full use of this class, your Vehicle _must_ have ITab_Vehicle_Upgrades in the inspectorTabs. This is not a problem if you're inheriting BaseVehiclePawn in the ThingDef. Same applies if you _do not_ want upgrades. You will need to write over `<inspectorTabs/>`
in your Vehicle ThingDef and remove it, otherwise you will encounter errors. The two are interconnected. I wish there was a better way for me to do this but just do it properly and there won't be issues.

The upgrades are broken up into 2 parts. The base fields of the upgrade, and the upgrade values themselves. Between all of the upgrades, everything will be the same (regardless of the class) apart from what is specifying to be upgraded. 
For example... in the StatUpgrade, there will be a `<values/>` field that is where you will specify the Stat and the amount it is upgrading by, but in the CannonUpgrade, there will _not_ be `<values/>` and instead it will be a `<cannonUpgrades/>` list specifying the cannons being added or modified with the upgrade. Just something to look out for so you know what you can and cannot copy / paste. For modders adding new upgrade types in C#, same applies. Just create the fields relevant to your upgrade type. They will behave the same way as the 2 upgrade types I have down below.

## XML
Note: For lining up the positioning of your UpgradeNodes, you can go to the Vehicles ModSettings -> DevMode Options (click middle button for dropdown list) -> Enable UpgradeTree Drawer Grid. This will show you the grid for where each node is placed.

You must include the UpgradeNode Class in order to grab the right upgrade type. This is essentially the same with CompProperties yea? You are specifying the class. For example:

CompProperties:
```xml
<li Class="Vehicles.CompProperties_UpgradeTree">
</li>
<li Class="Vehicles.CompProperties_Cannons">
</li>
```

UpgradeNode:
```xml
<li Class="Vehicles.StatUpgrade">
</li>
<li Class=Vehicles.CannonUpgrade">
</li>
```

Full XML examples:
```xml
<li Class="Vehicles.CompProperties_UpgradeTree">
        <li Class="Vehicles.StatUpgrade">
                <!-- Similar to defName, this must be Unique, however it only needs to be unique for this upgrade tree. You can use this same
                     upgrade ID in other upgrade trees -->
	        <upgradeID>Armor_I</upgradeID>
                <!-- Label Displayed in UpgradeTree window -->
                <label>Steel Plating</label>
                <!-- Texture for UpgradeNode on UpgradeTree -->
	        <imageFilePath>UI/UpgradeTree/ArmorBG</imageFilePath>
                <!-- Coordinate on UpgradeTree Grid -->
	        <gridCoordinate>(2,2)</gridCoordinate>
                <!-- Label displayed above UpgradeNode -->
	        <rootNodeLabel>Armor</rootNodeLabel>
                <!-- Description displayed in info box in UpgradeTree -->
	        <informationHighlighted>1-inch steel plating for standard defense against bullets and low caliber cannons.</informationHighlighted>
		<!-- Disable ability to upgrade node if this UpgradeNode is upgraded (optional) 
                     (Allows creating split paths in UpgradeTree where choices matter, disables path if this is chosen) -->
                <disableIfUpgradeNodeEnabled></disableIfUpgradeNodeEnabled>

                <!-- Time / Work required to upgrade (See note below this for more information) -->	
	        <upgradeTime>9h</upgradeTime>

                <!-- StatUpgrade specific: {Armor, Speed, CargoCapacity, FuelConsumptionRate, FuelCapacity} -->
	        <values>
		        <li>
			        <key>Armor</key>
			        <value>10</value>
		        </li>
		        <li>
			        <key>Speed</key>
			        <value>-0.1</value>
		        </li>
	        </values>
                <!-- Ingredients filter, same filter as RecipeDefs (still work in progress for Stuffables) -->
	        <ingredients>
		        <li>
			        <filter>
				        <thingDefs>
					        <li>Steel</li>
				        </thingDefs>
			        </filter>
			        <count>800</count>
		        </li>
	        </ingredients>
                <!-- ResearchDefs required to ugprade UpgradeNode (optional) (untested as of 8/7/2020) -->
	        <researchPrerequisites>
	        	<li></li>
	        </researchPrerequisites>
                <!-- Upgrade prerequisites (optional) (place upgradeID of prerequisite node here) -->
	        <prerequisiteNodes>
	                <li></li>
	        </prerequisiteNodes>
        </li>
        <li Class="Vehicles.CannonUpgrade">
	        <upgradeID>M2Browning</upgradeID>
	        <label>.50 cal Machine Gun</label>
	        <imageFilePath>UI/UpgradeTree/ArmorBG</imageFilePath>
	        <gridCoordinate>(26,2)</gridCoordinate>
	        <informationHighlighted>Double the pain at half the cost.</informationHighlighted>
                <upgradeTime>1w5d3h3000</upgradeTime>

	        <!-- CannonUpgrade specific (Learn to create CannonHandlers before using this, notes are there) key: CannonHandler value: VehicleRole -->
	        <cannonUpgrades>
		        <li>
			        <key>
				        <cannonDef>turret50cal</cannonDef>
				        <cannonRenderLocation>(-.44, .38)</cannonRenderLocation>
				        <cannonRenderOffset>(0, 0)</cannonRenderOffset>
									
				        <gizmoLabel>.50 Cal</gizmoLabel>
				        <targetPersists>true</targetPersists>
				        <autoTargeting>true</autoTargeting>
				        <manualTargeting>true</manualTargeting>
									
				        <angleRestricted>(300,60)</angleRestricted>
				        <aimPieOffset/>
				        <drawLayer>2</drawLayer>
									
				        <key>50cal</key>
				        <parentKey>mainTurret</parentKey>
			        </key>
			        <!-- If key exists, cannonId's will be concatenated to handler related to existing Key
	        	             Otherwise, a new VehicleRole will be created and you must fill in the fields currently missing here
	        	             (VehicleRole fields are only optional if you know the VehicleRole key will exist on the vehicle)
	        	        -->
			        <value>
				        <key>commander</key>
				        <cannonIds>
					        <li>mainTurret</li>
				        </cannonIds>
			        </value>
		        </li>
	        </cannonUpgrades>
	        <ingredients>
		        <li>
			        <filter>
				        <thingDefs>
					        <li>Steel</li>
				        </thingDefs>
			        </filter>
			        <count>900</count>
		        </li>
		        <li>
			        <filter>
				        <thingDefs>
					        <li>ComponentIndustrial</li>
				        </thingDefs>
			        </filter>
			        <count>6</count>
		        </li>
	        </ingredients>
	        <researchPrerequisites/>
	        <prerequisiteNodes>
		        <li>Cannons_I</li>
	        </prerequisiteNodes>
        </li>
</li>
```

**Note on `upgradeTime`:**
I've been split on whether or not to make upgrades require workToBuild or upgrade over time, so in the future I might make this an option specific to the upgrade. Either that or I'll make it an option in the mod settings. Due to this it's provided me a unique opportunity to make an easy to understand parser related to RimWorld's time system. Each "time stamp" has a number and a letter specifying what it is (upper / lower case is irrelevant). 

1d = 1 Day.  
5d4h = 5 Days + 4 Hours.  
3w1d200 = 3 Weeks + 1 Day + 200 Ticks.   

This means you can shortcut how much (approximate) time it should take to upgrade it with 1 colonist working on it (affected by construction of course) or you can ignore the time stamps and put in a number which will just say how many ticks it should be (same as workToBuild).

**Time Stamps:**  
T (or nothing) = tick  
H = hour  
D = day  
W = week  
Q = quadrum  
Y = year  

Complicating 1 field a bit... I know... but this will have some pretty neat functionality in the future don't worry.

## C# Modders
If you want to create your own upgrade, it's actually quite simple. You'll need to open up your project, and also open up my repository so you can look at the appropriate classes. I would first take a look at [UpgradeNode](https://github.com/SmashPhil/Vehicles/blob/v.2.0/Source/Vehicles/CustomFeatures/UpgradeNode.cs)
to get a good understanding of the abstract class you'll be inheriting. There is also documentation there so you can see what options you have.
Then, you should take a look at both of my implementations: [StatUpgrade](https://github.com/SmashPhil/Vehicles/blob/v.2.0/Source/Vehicles/CustomFeatures/StatUpgrade.cs) and [CannonUpgrade](https://github.com/SmashPhil/Vehicles/blob/v.2.0/Source/Vehicles/CustomFeatures/CannonUpgrade.cs).

Once you've become familiar with what's going on behind the scenes, you can create your class. It will look a little something like this...

```csharp
public class ExampleUpgrade : UpgradeNode
{
        //You'll want to include your field here for storing the upgrade values
        public Dictionary<SomeGenericClassOrStruct, Value> yourFieldHere = new Dictionary<Something, Value>();

        public ExampleUpgrade ()
        {
        }

        public ExampleUpgrade (ExampleUpgrade reference, VehiclePawn parent) : base(reference, parent)
        {
            yourFieldHere = reference.yourFieldHere;
        }

        //Appends this to the uniqueID for Deep Saving, prevents conflicts with multiple upgrade Types
        public override string UpgradeIdName => "ExampleUpgrade";

        //Recommended
        public override void OnInit()
        {
            base.OnInit();
            //if you need to perform some action upon creation of this UpgradeNode, do it here.
            //for example.. making sure collections like yourFieldHere are not null
        }

        //Required
        public override void Upgrade(VehiclePawn vehicle)
        {
            //Action to be performed upon upgrading of this UpgradeNode (add your values here to the VehiclePawn or comp class of your choosing)
        }

        //Required
        public override void Refund(VehiclePawn vehicle)
        {
            //Opposite of Upgrade(), undo the upgrade action in the Upgrade method upon refunding of this UpgradeNode
        }

        //Make sure to save yourFieldHere (and make sure you call base.ExposeData() so the other fields in the base class get called, easy to miss)
        public override void ExposeData()
        {
            base.ExposeData();
            //Make sure your LookMode types are accurate...
            Scribe_Collections.Look(ref yourFieldHere, "yourFieldHere", LookMode.Deep, LookMode.Value);
        }
    }
```