# THIS CHANGE IS NOT LIVE. Do not attempt to use API V2!
#### If you need to get back to V1 ConfigInfoContainer, [CLICK HERE](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ConfigInfoContainer)

ConfigInfoContainer is a Lua-representation of `XMODCONFIG.config.patch`, with potential minor modifications.

# Indices
### string FriendlyName
A user-friendly display name for your mod. For instance, my personal mod would have this data set to `Spirit Guardian Mod Redux`.

### Dictionary<string, [ConfigInfoObject][1]> ConfigInfo
A lookup of every config key to its corresponding [ConfigInfoObject][1]. The key of a specific object in `ConfigInfo` will be identical to its corresponding [ConfigInfoObject][1]'s `key` property. For instance:
```lua
local targetKey = "myConfigKey"
local myConfigObject = ConfigInfo[targetKey]
print(myConfigObject.key == targetKey)
-- > true
```

[1]: https://github.com/XanTheDragon/XModConfig/wiki/API-V2-Reference:-ConfigInfoObject