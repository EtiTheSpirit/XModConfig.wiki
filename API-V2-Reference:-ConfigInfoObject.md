# THIS CHANGE IS NOT LIVE. Do not attempt to use API V2!
#### If you need to get back to V1 ConfigInfoObject, [CLICK HERE](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ConfigInfoObject)
ConfigInfoObject is a packet of data used to represent a specific configuration key and its associated data. A mod can specify as many of these as necessary. This stores information necessary for XModConfig to handle a given piece of config data.

# Properties
### string Key
The key this configuration value has associated with it.

### [Variant][2] Default
The default value that this config key will be given if it does not already have a value.

### [boolean?][1] EnforcePrimitiveType
If true, the value type of this config key will be enforced so that it is equal to the value type of `Default` (e.g. if `Default` is a number, then the value stored in this config key can *only* be number - nothing else). This is mainly enforced in the GUI. The GUI will prevent users from entering text if `Default` is a number and `EnforcePrimitiveType` is true, for instance. If this is false, the config value will show up as a text box no matter what type the default value is. This must be true to leverage the unique UI elements for specific types. **This does NOT apply if `Default` is an array or table.** If `Default` is an array or table, the GUI will behave as if `EnforcePrimitiveType` is true no matter what.

### [boolean?][1] ResetIfEmpty
If true, and if the value type is enforced to `number`, dropping focus on the textbox if it is empty (e.g. erasing it all, pressing enter) will cause it to be reset its display `Default` and will write `Default` to the config key.

### [string?][1] Type
If defined, `Type` can be two types. See [KeyType][4] for the available types. A type overrides certain behaviors. 
###### If this is defined, `EnforcePrimitiveType` should remain undefined (do not enter it into your JSON key), and in Lua, it will always be `nil`.

### [DataLimits?][3] Limits
If specified, this table must have two values at a minimum. Its structure is `[min, max, isWholeOnly]`. `isWholeOnly` should be tested to be `== true` as it is not guaranteed to be a boolean value (it may be nil). This is only used if `default` is a `number` and `enforceType` is `true`. This limits the number value to be >= `min`, <= `max`, and if `isWholeOnly` is true, will enforce that it contains no decimals.

### table Display
Contains....

#### string Display.Name
The user-friendly name of this config key.

#### [string?][1] Display.Description
A more detailed description of what this config key does.

[1]: https://github.com/XanTheDragon/XModConfig/wiki/%3F-(Nullable)
[2]: https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-Variant
[3]: https://github.com/XanTheDragon/XModConfig/wiki/API-V2-Reference:-DataLimits
[4]: https://github.com/XanTheDragon/XModConfig/wiki/API-V2-Reference:-KeyType