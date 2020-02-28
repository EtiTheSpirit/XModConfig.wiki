# THIS CHANGE IS NOT LIVE. Do not attempt to use this object!
Used in the `limits` key of a [ConfigInfoObject][1], this stores the limits for a numeric value. It is a `table` with unique formatting.

***
# NumericLimits in Lua
###### n.b. "in Lua" means when acquired via [XModConfig::GetConfigurableMods](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ModListTable)
```
{
	[1] = minimum_number,
	[2] = maximum_number,
	[3] = boolean_isWholeNumbersOnly
}
```
***
# As defined in JSON
In JSON, `NumericLimits` can be defined in **two distinct ways**.
###### n.b. XModConfig standards *explicitly state* that there is no "better choice". This formatting option exists so that modders can format their JSON in a way that best suits their personal preferences.

### Method #1: Array style
*Array Style* is used for simple implementations that you wish to keep short.
```
"limits" : [
	minimum_number,
	maximum_number,
	boolean_isWholeNumbersOnly
]
```
**Example:** `[0, 100, true]` will enforce that the number is within the range of 0 to 100, and is only whole numbers.

### Method #2: Object style
*Object Style* is part of the Mnemonic JSON Project and is an alternative method of defining limits. It is especially beneficial for those who wish to view their config objects via a data tree.
```
"limits" : {
	"min" : minimum_number,
	"max" : maximum_number,
	"isWhole" : boolean_isWholeNumbersOnly
}
```
**Example:** `{"min": 0, "max": 100, "isWhole": true}` will enforce that the number is within the range of 0 to 100, and is only whole numbers.

[1]: https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ConfigInfoObject