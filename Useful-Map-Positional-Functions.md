```lua
MinimapAPI:PlayerInRoom(room)
```
Returns true if the player's position is the same as this room's position

```lua
MinimapAPI:IsRoomAdjacent(room1, room2)
```
Returns true if a door can exist between these two rooms based on position.

```lua
MinimapAPI:GetPositionRelativeToDoor(room, doorslot)
```
Returns a vector corresponding to the position of a possible adjacent room from the door slot given.

```lua
MinimapAPI:IsPositionFree(position)
```
Given a position, returns true if no rooms are occupying that space.

