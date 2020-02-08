```lua
MinimapAPI:AddRoom{
	ID = --any value. This is used to identify your room later.
	Position = --a vector representing the position of the room on the minimap.
	Shape = --a RoomShape enum value that represents the sprite on the minimap and where icons will be placed.
	PermanentIcons = --optional. A list of strings, where each string is the icon ID representing the room's type.
	LockedIcons = --optional. a list of strings like above, but this is only shown when the player does not know the room's type (eg locked shop, dice room)
	ItemIcons = --optional. a list of icon IDs that display on the map (eg keys and hearts). This will be overridden once the player enters this room.
	DisplayFlags = --optional. the display flags for the room. Matches the format of RoomDescriptor.DisplayFlags. Overrides self.Descriptor.DisplayFlags
	Clear = --optional. the clear boolean for the room. Overrides self.Descriptor.Clear
	Color = --optional. a Color object that is applied when this room is rendered on the map.
	Descriptor = --optional. a RoomDescriptor object if you are attaching a vanilla room to this table. Setting this will cause this room's display flags and clear boolean to be taken from this RoomDescriptor.

	AllowRoomOverlap = --optional. The API will automatically remove a room if you add this in the same position, setting this to true will disable this functionality.
}
```

MinimapAPI:AddRoom takes a table, with the keys as listed above.
Returns the room added which is a table containing all of the keys above, except for AllowRoomOverlap
(The argument table and the table returned are not the same)

Adding a room with no display flags or descriptor will render it completely hidden.
Position is not bounded, and can be any number. (Decimal, negative, massive)
The API is not strict about types, so try not to put a number into the PermanentIcons or something like that.

For what icon IDs you can use, see the Data section.

**Note:**

If you want to guarantee a unique ID, make it a table.

**Example:**
```lua
MinimapAPI:AddRoom{ID=50000,Position=Vector(6,3),Shape=RoomShape.ROOMSHAPE_2x1,PermanentIcons={"TreasureRoom"},DisplayFlags=5}
```
Spawns a 2 long 1 tall room at (6,3) with a treasure room icon.
