To account for more realistic behavior, I've added this CompProperty that will allow you to specify rects on your vehicle that are affected by the vehicle's movement, or "tracks." This means the vehicle can / will do damage to anything in its track, including pawns and foliage.  This component was made solely with the Tank in mind, but can be used for anything.

```xml

<!-- See below for details of the tracks struct-->
<tracks>
	<li>
		<trackPoint>
			<first>-1,-2</first>
			<second>-1,2</second>
		</trackPoint>
		<destroyableCategories>
			<li>Plant</li>
			<li>Pawn</li>
		</destroyableCategories>
        </li>
</tracks>
```

`tracks` is a list of `VehicleTracks` which store rects that will apply the vehicle's tracks.

```csharp
public struct VehicleTrack
{
        public Pair<IntVec2, IntVec2> trackPoint;

        public List<ThingCategory> destroyableCategories;
}
```

the `trackPoint` field is an integer offset from the vehicle's position. Think of the position as (0,0) with each integer being related to the vehicle's size (and where this track point is at in relation to the vehicle). So if the vehicle has a size of (3,3) then (0,0) is the very center of this 3x3 grid, where as (-1,1) would be the top left corner.

the following
```xml
<trackPoint>
        <first>-1,-2</first>
        <second>-1,2</second>
</trackPoint>
```
will draw a rect from (-1,-2) to (-1,2) and anything in the rect will be subject to damage. Here is a picture to illustrate.

![test](https://github.com/SmashPhil/Vehicles/blob/master/Textures/VehicleTracks.png)

The result is a set of tiles relative to the vehicle's position that will destroy whatever ThingCategories you listed are under it (triggers every time the vehicle's position changes). The end result is most often the vehicle clearing grass and trees, although you can run over pawns and kill them.

This component is subject to further change as I develop more specific vehicle pathing AI and categories to affect.