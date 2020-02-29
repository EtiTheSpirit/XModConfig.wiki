# THIS CHANGE IS NOT LIVE. Do not attempt to use API V2!
#### If you need to get back to V1 ConfigInfoContainer, [CLICK HERE](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ConfigInfoContainer)

ConfigInfoContainer is a Lua-representation of `XMODCONFIG.config.patch`, with potential minor modifications.

# Indices in Lua
###### n.b. "in Lua" means when acquired via [XModConfig::GetConfigurableMods](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ModListTable). The JSON formatting in XMODCONFIG.config.patch may be different, but it will not affect the data specified here.

### string FriendlyName
A user-friendly display name for your mod. For instance, my personal mod would have this data set to `Spirit Guardian Mod Redux`.

### Dictionary<string, [ConfigInfoObject][1]> ConfigInfo
A lookup of every config key to its corresponding [ConfigInfoObject][1]. The key of a specific object in `ConfigInfo` will be identical to its corresponding [ConfigInfoObject][1]'s `key` property. For instance:
```lua
local targetKey = "myConfigKey"
local myConfigObject = ConfigInfo[targetKey]
print(myConfigObject.key == targetKey)
```
`> true`

[1]: https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ConfigInfoObject