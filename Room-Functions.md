## Display Flags
```lua
room:IsVisible()
```
Returns true if this room has display flag 1 << 0 (visible on the minimap, not including room outline or icons)

```lua
room:IsShadow()
```
Returns true if this room has display flag 1 << 1

```lua
room:IsIconVisible()
```
Returns true if this room has display flag 1 << 2 (icons visible)

```lua
room:IsVisited()
```
Returns true if this room has been visited before

```lua
room:GetDisplayFlags()
```
Returns the room's display flags.

```lua
room:IsClear()
```
Returns the room's clear status.

```lua
room:Remove()
```
Removes the room from the minimap and returns it.

## Positional

```lua
room:GetAdjacentRooms()
```
Returns a table containing all rooms adjacent to this. This does not account for touching [rooms that aren't grid aligned](https://github.com/TazTxUK/MinimapAPI/wiki/If-rooms-aren't-aligned).
