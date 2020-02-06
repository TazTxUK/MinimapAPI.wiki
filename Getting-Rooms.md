```lua
MinimapAPI:GetCurrentRoom()
```
Returns the current room the player is theoretically in (according to their position on the minimap)
This will return nil if the player's position does not match up to any room.

```lua
MinimapAPI:GetRoom(Vector position)
```
Returns the room at the given position.

```lua
MinimapAPI:GetRoomByID(id)
```
Returns one room in the level with the given ID.
*So don't add more than one room with the same ID.*