
First, you must create the room's sprites and animations. There should be two sprites (small map and large map) for each state: **Unvisited**, **Semivisited** (Left room without clearing it), **Visited** and **Current**. If your room matches the size of any other room (eg 2x1), make sure that the crop x and crop y match the size of the base room (this is important for bounded map culling).

For examples on spriting rooms, see **gfx/ui/minimap1.png** in the game's resources, and **gfx/ui/minimapapi/custom_minimap1.png** in MinimapAPI's mod folder.

## New Method (Version 1.9)

```lua
MinimapAPI:AddRoomShape(id, small_anims, large_anims, Vector gridpivot, Vector gridsize, array<Vector> positions, array<Vector> iconpositions, Vector iconpositioncenter, array<Vector> adjacentcoords, array<DoorSlot> doorslots)
```
* **id** is any value used to identify the shape. Used as the value for Shape when adding a room. It is recommended you use a string, but numbers or even tables can be used instead.

* **small_anims** represents the sprites to be used for the room on the minimap (when small) and should be a table that contains four animation tables like this: {sprite=(a sprite object),anim=(a string with the name of an animation),frame=(the frame number)}. The **small_anims** table must be laid out like so: {RoomUnvisited=(anim table),RoomVisited=(anim table),RoomCurrent=(anim table),RoomSemivisited=(anim table)}.
* **large_anims** is the same as small_anims but for large sprites.
* **gridpivot** is the "top left" position of the room shape. It should always be (0,0) unless the room does not occupy the top left of its own bounding box (for example, an LTL room).
* **gridsize** is the bound size of the room. For 1x1, IH and IV rooms, this is (1,1). For IIV and 1x2, this is (1,2). For all L rooms and 2x2, this is (2,2).
* **positions** is a list of Vectors. Each vector is an occupied grid space. For 1x1 rooms, there will only be one occupied grid space, so there will only be one vector, (0,0). For 2x2 rooms, there are four occupied grid spaces, and so the list would be {(0,0),(1,0),(0,1),(1,1)}.
* **iconpositions** is the same as above, but for icons. (0,0) is the top left of the room, (0.5,0.5) is the bottom right of the top left room. (1,0) would be one room to the right and so on.
* **iconpositioncenter** is a Vector. It represents the position of an icon if there is only one icon in the room. Ideally, this should be in the center of the room.
* **adjacentcoords** should be a list of Vectors representing all positions adjacent to this room type. For a 1x1 room this would be {(-1,0),(0,-1),(1,0),(0,1)}
* **doorslots** is a list of DoorSlots that this room has. If the room is larger than 2x2, you may want to extend this beyond the vanilla game's enums using `MinimapAPI:GetDoorSlotValue(number doorgroup, number doordir)`, which can return a larger DoorSlot value.

## Old Method (Before Version 1.9)

Once the above pngs have been created, create the sprite in lua:
```lua
local custommapsmall = Sprite()
custommapsmall:Load("gfx/mymod/custommapsmall.anm2", true)
local custommaplarge = Sprite()
custommaplarge:Load("gfx/mymod/custommaplarge.anm2", true)
```
(It doesn't matter how many sprites are used, putting all sprites on one sheet or using multiple is fine)

For this example, I'll assume we're adding a simple 1x1 room with the string ID **"mycustomshape"**

To get the API to render your sprites, you must enter the following:
```lua
MinimapAPI.RoomShapeFrames["mycustomshape"] = {
	small = {
		["RoomUnvisited"] = {sprite = custommapsmall,anim = "RoomUnvisited",frame = 0},
		["RoomVisited"] = {sprite = custommapsmall,anim = "RoomVisited",frame = 0},
		["RoomSemivisited"] = {sprite = custommapsmall,anim = "RoomSemivisited",frame = 0},
		["RoomCurrent"] = {sprite = custommapsmall,anim = "RoomCurrent",frame = 0},
	},
	large = {
		["RoomUnvisited"] = {sprite = custommaplarge,anim = "RoomUnvisited",frame = 0},
		["RoomVisited"] = {sprite = custommaplarge,anim = "RoomVisited",frame = 0},
		["RoomSemivisited"] = {sprite = custommaplarge,anim = "RoomSemivisited",frame = 0},
		["RoomCurrent"] = {sprite = custommaplarge,anim = "RoomCurrent",frame = 0},
	},
}
```

The "grid pivot" is top-left most occupied space of your room. For nearly all cases this is just (0,0).

```lua
MinimapAPI.RoomShapeGridPivots["mycustomshape"] = Vector(0,0)
```

The grid size is just the maximum width and height taken up by your room. L rooms would be (2,2), 2x1 rooms would be (2,1), for example.

```lua
MinimapAPI.RoomShapeGridSizes["mycustomshape"] = Vector(1,1)
```

The positions are every space taken up by your room. 2x2 rooms have 4 of these, L rooms have 3. (0,0) is the top left of your room. For this example, a 1x1 room would only have one grid space occupied.

```lua
MinimapAPI.RoomShapePositions["mycustomshape"] = {Vector(0,0)}
```

The position of each icon is stored below. The first table is for when there is only one icon, the second table is for more than 1. This is often a hassle to do (especially for large rooms), so I have given two examples, one is icon positions being copied from an existing room type and the other shows adding positions manually.

```lua
--copying from 1x1 room
MinimapAPI.RoomShapeIconPositions[1]["mycustomshape"] = MinimapAPI.RoomShapeIconPositions[1][RoomShape.ROOMSHAPE_1x1]
MinimapAPI.RoomShapeIconPositions[2]["mycustomshape"] = MinimapAPI.RoomShapeIconPositions[2][RoomShape.ROOMSHAPE_1x1]
--manual example
MinimapAPI.RoomShapeIconPositions[1]["mycustomshape"] = {Vector(0,0)}
MinimapAPI.RoomShapeIconPositions[2]["mycustomshape"] = {Vector(0,0)}
```

You must also do this for the large variant. (For large rooms, there is an extra table for icons >= 3).

```lua
--copying from 1x1 room
MinimapAPI.LargeRoomShapeIconPositions[1]["mycustomshape"] = MinimapAPI.LargeRoomShapeIconPositions[1][RoomShape.ROOMSHAPE_1x1]
MinimapAPI.LargeRoomShapeIconPositions[2]["mycustomshape"] = MinimapAPI.LargeRoomShapeIconPositions[2][RoomShape.ROOMSHAPE_1x1]
MinimapAPI.LargeRoomShapeIconPositions[3]["mycustomshape"] = MinimapAPI.LargeRoomShapeIconPositions[3][RoomShape.ROOMSHAPE_1x1]
--manual example
MinimapAPI.LargeRoomShapeIconPositions[1]["mycustomshape"] = {Vector(0.25,0.25)}
MinimapAPI.LargeRoomShapeIconPositions[2]["mycustomshape"] = {Vector(0,0.25),Vector(0.5,0.25)}
MinimapAPI.LargeRoomShapeIconPositions[3]["mycustomshape"] = {Vector(0,0),Vector(0.5,0),Vector(0,0.5),Vector(0.5,0.5)}
```

Finally, you must set adjacent coords for the room
* **RoomShapeAdjacentCoords** is a list of vectors that contain adjacent rooms, not in any order.
* **RoomShapeDoorCoords** is a list of adjacent room vectors but with the index of the corresponding DoorSlot **+ 1**
* **RoomShapeDoorSlots** contains a list of DoorSlots that this room can have.

You can copy these if your shape matches that of an existing shape, but for this example I'm going to add a room type which can **only be entered from the north side.**

```lua
MinimapAPI.RoomShapeAdjacentCoords["mycustomshape"] = {Vector(0,-1)}
MinimapAPI.RoomShapeDoorCoords["mycustomshape"] = {[DoorSlot.UP0+1] = Vector(0,-1)}
MinimapAPI.RoomShapeDoorSlots["mycustomshape"] = {DoorSlot.UP0}
```
**The room shape should now be implemented.**

To add it onto a room, simply put your ID into the Shape index of the table in AddRoom:
```lua
MinimapAPI:AddRoom{Shape="mycustomshape"}
```
DONE!