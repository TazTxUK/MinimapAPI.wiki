```lua
MinimapAPI:SetPlayerPosition(Vector position)
```
Sets the player's position on the minimap

```lua
MinimapAPI:GetPlayerPosition()
```
Returns the player's map vector position relative to the top left of the map (0,0)

```lua
MinimapAPI:AddPlayerPositionCallback(modtable, func)
```
The function should take a room as first argument and a position as a second argument.
This function is for when you need to set player position at the exact time it changes.
Return vector position to set to that new position, or return nil to do nothing. You shouldn't use this unless you HAVE to.

