# STOP! If your mod doesn't require users to have XModConfig (you picked *Route #1* in Getting Started), these are the wrong instructions!

Implementation of XModConfig is incredibly straightforward. Let's look at a pseudo-code example. This script should be registered as a player script, which can be done by creating a player.config.patch file and referencing this lua file.

```lua
require("scripts/api/XModConfig.lua")

-- Specify an empty local for my mod's config object.
local MyModConfig

-- This function needs to be run after init() is done and before the first update() call. That's all that matters.
-- This can be done by storing a local boolean value named something like "hasDonePostInit", and if it's false, call this function at the top
-- of update().
function postinit()
	-- Create the mod container.
	MyModConfig = XModConfig:Instantiate("My mod ID here")
	
	-- try to get myConfigKeyHere, or true if it doesn't exist.
	sb.logInfo("My really cool bool is " .. tostring(MyModConfig:Get("myConfigKeyHere", true)))
end

-- Say you have code that runs every update, but it's something that the user can turn off.
function update()
	-- This will work just fine! Config values update in realtime. It's advised that you keep a tame scriptDelta however as this does filesystem calls for both safe and unsafe lua.
	if MyModConfig:Get("myConfigKeyHere", true) == true then
		-- do stuff if the feature is enabled
	end
end
```