# API V2 IS NOT LIVE! Do not attempt to use API V2!
A KeyType is a string value that corresponds to special behavior in the config GUI. When defined, it will override the behavior of config keys.

### KeyType - `keybind`
If `Type` is set to `keybind`, it causes the GUI to create a button that, when clicked, listens to the next key press. It will remember the key that is pressed. This behaves identically to Starbound's stock Controls menu. This type allows multiple keys to be assigned to the same action.

### KeyType - `keybindone`
Identical to `keybind`, but it cannot have multiple keys assigned to the same action, and can instead only have one key.