# API V2 IS NOT LIVE! Do not attempt to use API V2!
A KeyType is a string value that corresponds to special behavior in the config GUI. There are three possible values.

### KeyType - `keybind`
The `keybind` type causes the GUI to create a button that, when clicked, listens to the next key press. It will remember the key that is pressed. This behaves identically to Starbound's stock Controls menu. This allows multiple keys to be assigned.

### KeyType - `keybindone`
Identical to `keybind`, but it cannot have multiple keys assigned to the same action.

### KeyType - `array`
This key type is a list of objects. The array's limits can be defined via defining information in the `Limits` field of the [ConfigInfoObject][1]. See [DataLimits][2] for more information.

[1]: https://github.com/XanTheDragon/XModConfig/wiki/API-V2-Reference:-ConfigInfoObject
[2]: https://github.com/XanTheDragon/XModConfig/wiki/API-V2-Reference:-DataLimits