# THIS CHANGE IS NOT LIVE. Do not attempt to use API V2!
ConfigInfoContainer is a Lua-representation of `XMODCONFIG.config.patch`, with potential minor modifications.

# Indices in Lua
###### n.b. "in Lua" means when acquired via [XModConfig::GetConfigurableMods](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ModListTable). The JSON formatting in XMODCONFIG.config.patch may be different, but it will not affect the data specified here.

### string FriendlyName
A user-friendly display name for your mod. For instance, my personal mod would have this data set to `Spirit Guardian Mod Redux`.

### Dictionary<string, [ConfigInfoObject][1]> ConfigInfo
An array of config information used to display in the GUI, as well as storing the config keys and their default values.

[1]: https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ConfigInfoObject