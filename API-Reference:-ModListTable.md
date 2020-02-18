ModListTable is a stock Lua `table` and is not a unique class representation, but it is receiving its page to better detail its structure without trying to cram it into the small space available on the other page.

# Indices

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