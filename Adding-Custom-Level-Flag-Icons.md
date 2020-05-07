This feature was implemented by [SweetMNM](https://github.com/SweetMNM).
```lua
MinimapAPI:AddMapFlag(
  any id,
  function condition,
  Sprite sprite,
  string animName,
  (number or function) animFrame
)
```

* **id** is a unique id used to identify the level flag icon.
* **condition** is a function that returns true if the icon should show.
* The **sprite**, **animName** and **animFrame** represent which animation and which frame of animation the map should show.
  * **animFrame** can also be a function which returns a number.