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
**DEPRECATED**, use `room.DisplayFlags` instead
Returns the room's display flags.

```lua
room:IsClear()
```
**DEPRECATED**, use `room.Clear` instead
Returns the room's clear status.

```lua
room:SetDisplayFlags()
```
**DEPRECATED**, use `room.DisplayFlags` instead
Sets the room's display flags.

## Positional

```lua
room:GetAdjacentRooms()
```
Returns a table containing all rooms adjacent to this
