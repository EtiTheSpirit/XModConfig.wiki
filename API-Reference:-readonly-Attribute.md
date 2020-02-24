If a property has the `[readonly]` attribute applied to it, then the applicable value can only be read from. Attempting to write to the value will throw an error.

## Examples

### 1. Using readonly
If documentation specifies `string MyString [readonly]`, and you attempt to run code like this:
```lua
Object.MyString = "Hello, world!"
```
Then execution will terminate, throwing the error `Can't set value.`

### 2. Not using readonly
If documentation specifies `string MyString` (without the readonly), and you attempt to run code like this:
```lua
Object.MyString = "Hello, world!"
```
Then execution will continue normally, and `MyString` will be set to `"Hello, world!"`