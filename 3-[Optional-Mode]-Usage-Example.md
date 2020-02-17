# STOP! If your mod requires users to have XModConfig no matter what (you picked *Route #2* in [Getting Started](https://github.com/XanTheDragon/XModConfig/wiki/Getting-Started)), these are the wrong instructions!
***

Implementing XModConfig when it may or may not even exist sounds difficult, but thankfully, it's not *too bad*. The setup process is relatively easy. It's virtually identical, except we go to the proxy, and use an if statement to check if the mod actually exists.

**Let's look at a real world example from my Spirit Guardian race mod:** In my mod, I have radio messages that appear on March 11 to recognize the anniversary of *Ori and the Blind Forest*. Whether or not these messages show is something the user can configure via XModConfig, and my mod doesn't require that users have it.

```lua
-- require(lua radio message library)
-- require(initialization utility)
require("/scripts/xmodcfg_util/XModConfigProxy.lua")

-- POINT OF INTEREST #1: SPECIFY A LOCAL FOR THIS, AND GIVE IT NO VALUE (identical to "= nil")
local XModConfig

-- This represent my mod's actual config object, and is up here so we can use it anywhere in this script after it's defined.
local MyModConfig

function init()
	-- LuaRadioMessages is one of my classes that allows radioMessages to be constructed and sent purely in Lua.
	self.oriBirthdayMessage = LuaRadioMessage:NewMessage({
		text = "blah blah blah, it's the game's anniversary, other code was here but I'm shortening it";
	})
end

-- This is added by my library "InitializationUtility". It's a function that runs AFTER init (this is important!) but BEFORE the first update() call.
function postinit()
	
	-- After init() finishes, you need to run this. This is the most important part 
	-- TryGetXModConfig() is defined by the proxy script.
	-- This will either return the XModConfig library, which we promptly set the local up above to, or it will return nil.
	XModConfig = TryGetXModConfig()
	
	-- If we do have the mod, XModConfig will exist in the context identically to if we called require("/scripts/api/XModConfig.lua")
	-- We need to do a null check however.
	
	local cfg -- This is my custom configuration object.
	if XModConfig ~= nil then
		cfg = XModConfig:Instantiate("OriModRedux")
		MyModConfig = cfg
	else
		sb.logInfo("XModConfig is not installed.")
	end
	
	-- I start by defining a default value.
	local messagesEnabled = true
	
	-- Now if our custom config isn't nil, and its ReferenceType is not 2 (2 = error, refer to API)...
	if cfg ~= nil and cfg.ReferenceType ~= 2 then
		-- We can get the actual value out of config.
		messagesEnabled = cfg:Get("eventMessagesEnabled", true)
	end
	
	-- From here, we handle accordingly.
	if messagesEnabled then
		self.oriBirthdayMessage:SendToEntityInWorld(entity, world)
	end
end
```