ConfigInfoObject is a packet of data used to represent a specific configuration key and its associated data. A mod can specify as many of these as necessary. This stores information necessary for XModConfig to handle a given piece of config data. Do note that the names of these values do not follow the standard PascalCase naming convention, and instead use camelCase.

# Properties
### string key
The key this configuration value has associated with it.

### Tuple<string, boolean, number> default
The default value that this config key will be given if it does not already have a value. This can be any Lua primitive type except for tables.

### [boolean?][1] enforceType
If true, the value type of this config key will be enforced so that it is equal to the value type of `default` (e.g. if `default` is a number, then the value stored in this config key can *only* be number - nothing else). This is mainly enforced in the GUI. The GUI will prevent users from entering text if `default` is a number and `enforceType` is true, for instance. If this is false, the config value will show up as a text box no matter what type the default value is. This must be true to leverage the unique UI elements for specific types.

### [table?][1] limits
If specified, this table must have two values at a minimum. Its structure is `[min, max, isWholeOnly]`. `isWholeOnly` should be tested to be `== true` as it is not guaranteed to be a boolean value (it may be nil). This is only used if `default` is a `number` and `enforceType` is `true`. This limits the number value to be >= `min`, <= `max`, and if `isWholeOnly` is true, will enforce that it contains no decimals.

### table display
Contains....

#### string name
The user-friendly name of this config key.

#### [string?][1] description
A more detailed description of what this config key does.

[1]: https://github.com/XanTheDragon/XModConfig/wiki/%3F-(Nullable)