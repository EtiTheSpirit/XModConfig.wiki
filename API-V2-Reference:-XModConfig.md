# API V2 IS NOT LIVE! Do not attempt to use API V2!
#### If you need to get back to V1 XModConfig, [CLICK HERE](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-XModConfig)
XModConfig is the core static class that marshals access to mod configuration entities. Through it's constructor method, `Instantiate`, mods' configurations can be accessed.

# Constructors

### [Configuration][1] XModConfig:Instantiate(string *modName*)
Attempts to instantiate a new [Configuration][1] from the given mod name. This has several cases in which it will error (and return nil), including:
* If the `modName` parameter isn't a string
* If the `modName` parameter is empty or is only whitespace
* If the `modName` parameter violates naming standards (must strictly use `a-z A-Z 0-9 +-_`, space included)
* If it is called before `sb` exists in the environment
* XModConfig is not installed properly due to the `RootSys` component being missing.
* The given `modName` is not registered in `XMODCONFIG.config`

# Properties

### bool IsUnsafeLuaEnabled *[`[readonly]`][4]*
True if Starbound is allowing full Lua access because the user set safeScripts=false to true in their game data file. If this is true, the config will save to a local file present in...
* `%appdata%\.StarboundModConfigs\modName\config.cfg` on Windows
* `~/.StarboundModConfigs/modName/config.cfg` on OS-X and Linux.

# Methods
###### n.b. if you are unfamiliar with this, methods are called with `:`, not `.` -- XModConfig:Method()

### [ModListTable][3] GetConfigurableMods()
Returns the list of registered mods. See [ModListTable][3] for more information. **Notice:** If XModConfig is not installed properly, this will return nil.

### boolean IsModRegistered(string *modName*)
Tests whether or not the specified mod name has been registered in XModConfig properly (via patching `XMODCONFIG.config`). If the given `modName` parameter violates the rules as defined by the constructor (see `Instantiate` at the top), this method will return false regardless of whether or not that name has been defined in config, as it is an illegal name. This can be used to conditionally call `Instantiate` for certain cases where a mod may not exist, which is primarily in cases where a mod is used to expose config keys for another mod (secret configs, if you will)


### [boolean?][5] IsWindows()
Returns `nil` if `IsUnsafeLuaEnabled` is false. Returns `true` if the current OS is Windows (tested by looking for `windir` in the system environment variables) and `false` if it is not. This is mainly used by the GUI to display the config file path, but is exposed since it could be handy.

[1]: https://github.com/XanTheDragon/XModConfig/wiki/API-V2-Reference:-Configuration
[2]: https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-Variant
[3]: https://github.com/XanTheDragon/XModConfig/wiki/API-V2-Reference:-ModListTable
[4]: https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-readonly-Attribute
[5]: https://github.com/XanTheDragon/XModConfig/wiki/%3F-(Nullable)