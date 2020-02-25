The nullable attribute (Shown via appending a `?` after a type) means that a given value may deviate from the given type and be `nil` instead. Values not labeled as nullable will **never** be `nil` unless explicitly stated otherwise.

## Example

### 1. Nullable Boolean
If documentation defines `boolean? MyBool` then `MyBool` *may be nil*. In cases like this, especially in booleans, **it is required that you use `if MyBool == nil` to determine if it is `nil`.** (Do NOT use `if not MyBool` as this will run for both `nil` and `false`, which may produce undesired behavior!)

### 2. Stock Boolean
If documentation defines `boolean MyBool`, then `MyBool` will always be either `true` or `false` - no exceptions.

