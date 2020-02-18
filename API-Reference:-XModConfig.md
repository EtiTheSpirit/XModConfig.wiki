XModConfig is the core static class that marshals access to mod configuration entities. Through it's constructor method, `Instantiate`, mods' configurations can be accessed.

# Constructors

### [ConfigContainer][1] XModConfig:Instantiate(*string* modName)
Attempts to instantiate a new [ConfigContainer][1] from the given mod name. This has several cases in which it will error, including:
* If the `modName` parameter isn't a string
* If the `modName` parameter is empty or is only whitespace
* If the `modName` parameter violates naming standards (must strictly use `a-z A-Z 0-9 +-_`, space included)
* If it is called before `init` completes (specifically tests if `sb` exists in the current context. If it doesn't an error is thrown.)
* XModConfig is not installed properly due to the `RootSys` component being missing.
* The given `modName` is not registered in `XMODCONFIG.config`

# Properties

### bool IsUnsafeLuaEnabled [readonly]
True if Starbound is allowing full Lua access because the user set safeScripts=false to true in their game data file. If this is true, the config will save to a local file present in...
* `%appdata%\.StarboundModConfigs\modName\config.cfg` on Windows
* `~/.StarboundModConfigs/modName/config.cfg` on OS-X and Linux.

# Methods

### [ModListTable][3] GetConfigurableMods()
Returns the list of registered mods. See [ModListTable][3] for more information. **Notice:** If XModConfig is not installed properly, this will return nil.



[1]: https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ConfigContainer
[2]: https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-Variant
[3]: https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ModListTable