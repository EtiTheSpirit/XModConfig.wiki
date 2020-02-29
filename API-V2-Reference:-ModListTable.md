# API V2 IS NOT LIVE! Do not attempt to use API V2!
#### If you need to get back to V1 ModListTable, [CLICK HERE](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ModListTable)

ModListTable is a stock Lua `table` and is not a unique class representation, but it is receiving its page to better detail its structure without trying to cram it into the small space available on the other page.

# Indices

### string[] RegisteredMods
This array is a list of strings storing every registered mod name (registered via `XMODCONFIG.config.patch`)

### Dictionary<string, [ConfigInfoContainer][1]> ModConfigs
ModList is a table where the keys are registered mod names, and the values are ConfigInfoContainers, which are identical to the contents of the applicable XMODCONFIG.config.patch.

For instance:
```lua
ModList = {
    ["myModName"] = (CONFIG INFO FOR myModName),
    ["otherModName"] = (CONFIG INFO FOR otherModName),
    ...
}
```

[1]: https://github.com/XanTheDragon/XModConfig/wiki/API-V2-Reference:-ConfigInfoContainer