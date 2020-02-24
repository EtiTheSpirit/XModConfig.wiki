# Welcome to the XModConfig wiki!

Here, you will see various tutorials on how to implement XModConfig, as well as a full-fledged and neatly organized API documentation page.

# Tutorial: How To Install
**It is strongly recommended that you install from Steam, as Steam builds are guaranteed to be stable.**

You will want to go to the Steam Workshop for Starbound and install all three components of XModConfig.
1) [The Root Systems](https://steamcommunity.com/sharedfiles/filedetails/?id=1998924334)
2) [The API](https://steamcommunity.com/sharedfiles/filedetails/?id=1998920174)
3) [The GUI](https://steamcommunity.com/sharedfiles/filedetails/?id=1998921194)

After this, you're done! From here, it is ***VERY STRONGLY ADVISED*** that you get Quickbar Mini ([Click Here](https://steamcommunity.com/sharedfiles/filedetails/?id=1088459034)) as this allows you to access the config GUI without the need of an item.

If you cannot install Quickbar Mini for any reason, follow these steps:
1) Enable administrator mode by entering `/admin` into the chat.
2) Move your mouse cursor so that it is on top of your player.
3) Enter `/spawnitem xmodconfigurator` into the chat and press enter. It will spawn the item at your cursor. Use this item to open the config GUI.
4) Turn administrator mode off by entering `/admin` into the chat again.

# Tutorial: Setting Up The API (For Developers)
* [Step 1: Getting Started](https://github.com/XanTheDragon/XModConfig/wiki/1---Getting-Started)
* [Step 2: Telling XModConfig Your Mod Exists](https://github.com/XanTheDragon/XModConfig/wiki/2---%5BBoth-Modes%5D-Updating-your-mod-to-contain-XModConfig)
* [Step 3a: Implementation (Required Mode)](https://github.com/XanTheDragon/XModConfig/wiki/3-%5BRequired-Mode%5D-Usage-Example)
* [Step 3b: Implementation (Optional Mode)](https://github.com/XanTheDragon/XModConfig/wiki/3-%5BOptional-Mode%5D-Usage-Example)

# API Reference
### Main Classes
* **[XModConfig](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-XModConfig)**
* [ConfigContainer](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ConfigContainer)

### Sub-Classes
* [ModListTable](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ModListTable)
* [ConfigInfoContainer](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ConfigInfoContainer)
* [ConfigInfoObject](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-ConfigInfoObject)

### Other
* [`readonly` Attribute](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-readonly-Attribute)
* [Variant](https://github.com/XanTheDragon/XModConfig/wiki/API-Reference:-Variant)
* [? (Nullable)](https://github.com/XanTheDragon/XModConfig/wiki/%3F-(Nullable))