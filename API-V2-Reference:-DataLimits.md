# THIS CHANGE IS NOT LIVE. Do not attempt to use API V2!
Used in the `Limits` key of a [ConfigInfoObject][1], this stores the limits for a numeric value. It is a Lua `table`.

# Indices
## .. If this is limiting a numeric config value.
### [number?][2] Min
This defines the minimum value that can be entered into the config GUI. If the value is less than this, it will be clamped so that it is equal to this value. For instance, if `Min = -100` and the user enters `-101`, it will be clamped to `-100`. If this is not defined in JSON, it will be assumed to be negative infinity (`-math.huge`), and by extension, behave as if there is no lower limit.

###### n.b. If this value is greater than `Max`, then the values of `Min` and `Max` will be swapped so that `Min` will *always* be <= `Max`.

### [number?][2] Max
This defines the maximum value that can be entered into the config GUI. If the value is greater than this, it will be clamped so that it is equal to this value. For instance, if `Max = 100` and the user enters `101`, it will be clamped to `100`. If this is not defined in JSON, it will be assumed to be positive infinity (`math.huge`), and by extension, behave as if there is no upper limit. 

###### n.b. If this value is less than `Min`, then the values of `Max` and `Min` will be swapped so that `Max` will *always* be >= `Min`.

### [boolean?][2] IsWhole
If true, the value entered into the GUI must be a whole number and will not allow entering `,` or `.` (both behaving as decimal points). If the config value is not a whole number, it will be rounded via `math.floor(value + 0.5)`. If undefined, it is assumed to be false. 

***

## .. If this is limiting an array or dictionary value
### [number?][2] Length
If defined, this is the predetermined number of entries that exist in the table. Its length cannot be changed. **This will cause an error to occur on instantiation if its value is <= 0.**

###### n.b. if `Length` is defined, *`MaxLength` is ignored.*

### [number?][2] MaxLength
If defined, this is the maximum possible number of entries that exist in the table. Users will be allowed to add entries until the number of entries in the table meets this value. **This will cause an error to occur on instantiation if its value is <= 0.**

### [string?][2] EnforcedType
If defined, this enforces that the values of the table are only of the given type. For the available types, see [ArrayDataType][3]. **This will cause an error to occur on instantiation if its value is not a valid ArrayDataType.** If this is not specified, it assumes `string`.

**Example:**
```
"limits" : {
	// Pertains to if the key is a numeric value.
	"Min" : minimum_number,
	"Max" : maximum_number,
	"IsWhole" : boolean_isWholeNumbersOnly,

	// Pertains to if the key is an array
	"Length" : predefined_length,
	"MaxLength" : maximum_length,
	"EnforcedType" : ArrayDataType
}
```

[1]: https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ConfigInfoObject
[2]: https://github.com/XanTheDragon/XModConfig/wiki/%3F-(Nullable)
[3]: https://github.com/XanTheDragon/XModConfig/wiki/API-V2-Reference:-ArrayDataType