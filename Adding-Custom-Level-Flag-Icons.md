This feature was implemented by [SweetMNM](https://github.com/SweetMNM).
```lua
MinimapAPI:AddMapFlag(
  any id,
  function condition,
  Sprite sprite,
  string animName,
  number animFrame
)
```

* **id** is a unique id used to identify the level flag icon.
* **condition** is a function that returns true if the icon should show.
* The remaining arguments are the sprite, animation name and frame of the icon.