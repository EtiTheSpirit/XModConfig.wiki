# API V2 IS NOT LIVE! Do not attempt to use API V2!
#### If you need to get back to V1 ConfigContainer, [CLICK HERE](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ConfigContainer)

Configuration is the object created by XModConfig's constructor. This object allows editing of configuration data for a specific mod. It used to be called `ConfigContainer` in V1.

# Properties

### [player][1] **Player** *[`[readonly]`][3]*
A reference to the current player. This will only be set if `player` exists in the current script context, and will be nil otherwise.

### int **EntityId** *[`[readonly]`][3]*
A reference to the ID of the current player's entity. This will be only set if both `entity` and `world` exist in the current script context, and if `entity` points to the player (and not something else, like the player's mech). This will be nil otherwise.

### int **ReferenceType** *[`[readonly]`][3]*
Represents the current manner in which the ConfigContainer is able to store data.
* This will be -1 if XModConfig is not installed properly.
* This will be 0 if XModConfig is using a player reference.
* This will be 1 if XModConfig is using an entity ID (via world + entity)
* This will be 2 if XModConfig was not able to create a configuration representation in the current context due to player, world, and entity all being nil (or entity not being the player)
* This will be 3 if unsafe Lua is enabled and no references are required to make a configuration work.

### boolean **IsUnsafeLuaEnabled** *[`[readonly]`][3]*
A direct reference to XModConfig.IsUnsafeLuaEnabled. True if Starbound is allowing full Lua access because the user set unsafe Lua to `true` in their game data file.

### string **ModName** *[`[readonly]`][3]*
A reference to this mod's ID. This is identical to the string parameter that **XModConfig::Instantiate** was called with.

### table **RawJSON** *[`[readonly]`][3]*
A reference to the raw JSON data stored if unsafe Lua is enabled.

### [ConfigInfoContainer][4] **RegistryJSON** *[`[readonly]`][3]*
A reference to the raw config data for this mod, exposing information such as default values, and various UI element components (e.g. display name and description).

# Methods

### void **Set**(string *key*, [Variant][2] *value*)
Sets the specified config key to the given value. This will error if `key` is not a `string`, or if `value` is `userdata` (or otherwise can't be serialized into JSON)

### [Variant][2] **Get**(string *key*, [[Variant][2] *defaultValue* = nil], [bool *setIfDoesntExist* = false])
Attempts to get the value associated with the given config key, or returns `defaultValue` if the key has no associated value. If `setIfDoesntExist` is true, the configuration system will set `key` to `defaultValue` in data persistence automatically. This will error if `key` is not a `string`

### void Remove(string *key*)
Identical to calling Set(*key*, nil). Serves as a mnemonic reference. This will error if `key` is not a `string`

### [Variant][2] **GetDefault**(string *key*)
Attempts to get the default value associated with this key. If this key does not explicitly have a default value defined in the registry, this method will return `nil`.

[1]: https://starbounder.org/Modding:Lua/Tables/Player
[2]: https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-Variant
[3]: https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-readonly-Attribute
[4]: https://github.com/XanTheDragon/XModConfig/wiki/API-V2-Reference:-ConfigInfoContainer