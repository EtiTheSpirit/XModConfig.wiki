# API V2 IS NOT LIVE! Do not attempt to use API V2!
ArrayDataType is an enumeration that represents the available value types that can be stored in both array and dictionary values. When specified in JSON, it can use both the numeric value and the string name.

# Values
| Value | Name | Description |
| --- | --- | --- |
| 0 | string | Enforces that the values stored in the table are strings. |
| 1 | number | Enforces that the values stored in the table are numbers that can have decimal values. |
| 2 | integer | Enforces that the values stored in the table only use whole numbers. |
| 3 | boolean | Enforces that the values stored in the table are booleans. |