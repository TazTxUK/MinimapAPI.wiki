**This page is for those who want to add Minimap API into their mod files so that it does not require the workshop version. You must do this if you want to guarantee that the end user has MinimapAPI.**

## 1. Copy the files from this git into your mod

(Excluding the top most main.lua, README.md and .gitignore)

If you have a git for your mod, I recommend requiring the master branch of the API as a submodule so that you always have the updated version.

I recommend making a fork or cloning if you're going to modify code, but you should try to avoid modifying any functions or tables from directly within your branch's map api script files.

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

This API is designed so that multiple mods can have it built in and everything still works. But only one version will load in (the first mod on the list to have it, which is usually the workshop version), and you should only change crucial MinimapAPI functions if your version loaded in.

The file scripts/minimapapi/version.lua contains a string pertaining to the current version (or branch) of the API. You should change this to be something else, for example
```lua
MinimapAPI.Version = "myCoolMod"
```
## 4. (Optional) If your mod has save data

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

You don't have to add credit but if you do, you should name **Taz** and **Wofsauge**.