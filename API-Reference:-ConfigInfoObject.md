ConfigInfoObject is a packet of data used to represent a specific configuration key and its associated data. A mod can specify as many of these as necessary. This stores information necessary for XModConfig to handle a given piece of config data. Do note that the names of these values do not follow the standard PascalCase naming convention, and instead use camelCase.

# Properties
### string key
The key this configuration value has associated with it.

### Tuple<string, boolean, number> default
The default value that this config key will be given if it does not already have a value. This can be any Lua primitive type except for tables.

### boolean? enforceType
###### n.b. ? means "nullable", or optional. THIS VALUE MAY BE NIL!
If true, the value of this config key will be enforced so that it is equal to the value of `default`. This is mainly enforced in the GUI. The GUI will prevent users from entering text if `default` is a number and `enforceType` is true, for instance. If this is false, the config value will show up as a text box no matter what type the default value is. This must be true to leverage the unique UI elements for specific types.

### table? limits
###### n.b. ? means "nullable", or optional. THIS VALUE MAY BE NIL!
If specified, this table must have two values at a minimum. Its structure is `[min, max, isWholeOnly]`. `isWholeOnly` should be tested to be `== true` as it is not guaranteed to be a boolean value (it may be nil).

### table display
Contains....

#### string name
The user-friendly name of this config key.

#### string? description
###### n.b. ? means "nullable", or optional. THIS VALUE MAY BE NIL!
A more detailed description of what this config key does.