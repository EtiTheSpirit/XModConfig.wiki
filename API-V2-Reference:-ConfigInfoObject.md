# THIS CHANGE IS NOT LIVE. Do not attempt to use API V2!
#### If you need to get back to V1 ConfigInfoObject, [CLICK HERE](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ConfigInfoObject)
ConfigInfoObject is a packet of data used to represent a specific configuration key and its associated data. A mod can specify as many of these as necessary. This stores information necessary for XModConfig to handle a given piece of config data.

# Properties
### string Key
The key this configuration value has associated with it.

### [Variant][2] Default
The default value that this config key will be given if it does not already have a value.

### [boolean?][1] ResetIfEmpty
If true, and if the default value is `number` or `string`, dropping focus on the textbox if it is empty (e.g. erasing it all, pressing enter) will cause it to be reset to the value of `Default` and write that to the config key rather than a nil / empty value.

### [string?][1] Type
See [KeyType][4] for the available types. A type overrides certain behaviors in the GUI and adds extra functionality, for instance, keybind behavior for text boxes.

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