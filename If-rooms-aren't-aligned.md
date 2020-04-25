The following functions are for rooms which are not lined up like the vanilla game. To be specific, the difference between their Xs and Ys are not integers. (eg Room 1 is at position (0,0) and Room 2 is at position (0.5,0)

**Using these functions are considerably more expensive.** You **do not** need this if your rooms are in line even if they aren't grid aligned. (eg Room 1 is at position (0.5,0) and Room 2 is at position (1.5,0)

```lua
MinimapAPI:IsPositionFreeNoAlign(Vector position, RoomShape roomshape (optional))
```
Gets whether the position given is free for the room shape given (or a 1x1 room if its not given).

**TODO:** Implement more functions.