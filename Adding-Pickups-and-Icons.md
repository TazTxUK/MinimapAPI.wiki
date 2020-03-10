**NOTE:** If you add a pickup or icon with the same ID as one that already exists, it will REPLACE the existing one.

### Adding Custom Pickups

```lua
MinimapAPI:AddPickup(id, Icon, EntityType, number variant, number subtype, function, icongroup, number priority)
--or
MinimapAPI:AddPickup{
	ID = --any
	Icon = --Icon
	Type = --EntityType
	Variant = --number variant
	SubType = --number subtype
	Call = --function
	IconGroup = --any
	Priority = --number
}
```

Adds a custom pickup to the pickup list. The API will automatically detect any pickup with the attributes given above in the current room and display the associated IconID on the minimap.

**The ID of the pickup MUST be unique, or else it will replace the existing one!!!**

* ID is any value that is used to uniquely identify this pickup.
* Icon is the id of any icon that is used to display the pickup on the minimap (See `MinimapAPI.AddIcon` and IconIDs section under Data)
  * Icon can also be a table of the form `{sprite=...,anim=...,frame=...,Color=(optional)...}`. This will add the icon to the list and apply it to the pickup straight away. If sprite isn't provided, the default small minimap sprite will be used instead. If anim and frame aren't provided, the API will not perform any functions on the sprite, requiring you to animate it. Color is multiplied onto the sprite, and is optional.
* EntityType is the type of the pickup.
* variant is the variant of the pickup. If nil or -1, all variants are accepted.
* subtype is the subtype of the pickup. If nil or -1, all subtypes are accepted.
* function is a function that takes the pickup as an argument and returns true if it can be displayed on the map, false otherwise. (Useful for pickups that have been collected but still exist) If nil, then the pickup will always be accepted if it matches the type, variant and subtype.
  * Minimap API has some built in functions if your pickup is similar to existing ones:
    * `MinimapAPI.PickupNotCollected` for cards, hearts, bombs, anything with the standard pickup animation.
    * `MinimapAPI.PickupChestNotCollected` for chests
    * `MinimapAPI.PickupSlotMachineNotBroken` for slot machines
* IconGroup (typically a string, but can be any value). If two or more icons are of the same icon group, and both want to be displayed, only the one with the highest priority will be shown. (For a list, see IconGroups under Data)
* Priority is a number. Icons with higher priorities will be displayed over other icons. Default = 13000

Example:
```lua
MinimapAPI:AddPickup("PillWhiteYellow","PillWhiteYellow",5,70,PillColor.PILL_WHITE_YELLOW,MinimapAPI.PickupNotCollected,"pills",6100)
```

### Adding Custom Icons

```lua
MinimapAPI:AddIcon(id, Sprite, string animationName, number frame, (optional) Color color)
```
* Adds a custom icon to the icon list, using the above parameters.
* id is for identifying this icon. You would input this into the Icon parameter of `MinimapAPI:AddPickup`. **The ID must be unique to other icons!**
* If Sprite isn't provided, MinimapAPI will use the small minimap sprite.
* If animationName and frame aren't provided, the API will not perform any functions on Sprite, requiring you to animate it.
* If frame isn't provided, 0 is used as the default.

* If you want to control the icon via your mod (such as animating it, changing animation frames, rotation etc), only give the sprite parameter and leave all the others blank or nil. The API will not attempt to change the sprite if this is the case.

```lua
MinimapAPI:RemoveIcon(id)
```

Remove a custom icon with the ID given.