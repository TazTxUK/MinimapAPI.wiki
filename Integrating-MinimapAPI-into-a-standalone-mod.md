## 1. Copy the files from this git into your mod

(Excluding the top most main.lua, README.md and .gitignore)

We recommend making a fork or cloning if you're going to modify code.

This should be so that the resources folder of MinimapAPI is in the top directory of your mod, with metadata.xml.

## 2. Require MinimapAPI in your main.lua

Using the following code:
```lua
if require("scripts.minimapapi.init") then
  -- This version has loaded!
  -- This if statement will not be true if another version of MinimapAPI loaded in first
end
```

## 3. Set the version of MinimapAPI

This API is built so that multiple mods can have it built in and everything still works. But only one version will load in, and you should only change crucial MinimapAPI functions if your version loaded in.

The file scripts/minimapapi/version.lua contains a string pertaining to the current version (or branch) of the API. You should change this to be something else, for example
```lua
MinimapAPI.Version = "myCoolMod"
```
## 4. (Optional) Prevent crash failsafe

MinimapAPI has a built in failsafe; it will crash whenever the animations haven't loaded properly. If you want to prevent this you must have this line in your code (it must execute before MC_POST_GAME_STARTED)
```lua
MinimapAPI.CrashOnBadLoad = false
```

## 5. (Optional) If your mod has save data

Stop MinimapAPI from writing to your save with the following:
```lua
if MinimapAPI.Version == "myCoolMod" then --make sure to do this!
  MinimapAPI.DisableSaving = true
end
```
And then add MinimapAPI's own data into your save table by adding this to your POST_GAME_STARTED and PRE_GAME_EXIT callbacks in a way similar to this:
```lua
-- SAVING GAME
mySuperCoolMod:AddCallback(
	ModCallbacks.MC_PRE_GAME_EXIT,
	function(self, menuexit)
		local mySuperCoolSaveData = {}
                if MinimapAPI.Version == "mySuperCoolMod" then
                        mySuperCoolSaveData.minimap = MinimapAPI:GetSaveTable(menuexit)
                end
		mySuperCoolMod:SaveData(json.encode(mySuperCoolSaveData))
	end
)

-- LOADING SAVED GAME
mySuperCoolMod:AddCallback(
	ModCallbacks.MC_POST_GAME_STARTED,
	function(self, loadedFromSave)
		if mySuperCoolMod:HasData() then
			local mySuperCoolLoadedData = json.decode(Isaac.LoadModData(mySuperCoolMod))
                        if MinimapAPI.Version == "mySuperCoolMod" then
                                MinimapAPI:LoadSaveTable(mySuperCoolLoadedData.minimap,loadedFromSave)
                        end
		end
	end
)

```

## 6. Credit your bois
We can't force you, but it'd be nice if you did.

_- Taz and Wofsauge_