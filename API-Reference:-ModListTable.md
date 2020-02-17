# API
ModListTable is a stock Lua `table`, but its structure is unique.

# This table will contain two indices

### array ModsWithConfig
This array is a list of strings storing every registered mod name (registered via `XMODCONFIG.config.patch`)

### table ModList
ModList is a table where the keys are registered mod names, and the values are the root table patched in via `XMODCONFIG.config.patch`.

For instance:
```lua
ModList = {
    ["myModName"] = {
        FriendlyName = "My Friendly Mod Name",
        ConfigInfo = { ... }
    },
    ...
}
```