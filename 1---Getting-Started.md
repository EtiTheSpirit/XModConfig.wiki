There are two possible ways your mod can employ the use of XModConfig.

## Step 1 // Route #1: Optional Mode
=> Your mod *optionally* uses XModConfig, and *will* work without it installed. 
**Only follow this step if you are taking Route #1.**

Create a new file `/scripts/xmodcfg_util/XModConfigProxy.lua` and give it the contents of this file: https://github.com/XanTheDragon/XModConfig/blob/DEVELOPER_RESOURCES/scripts/xmodcfg_util/XModConfigProxy.lua

You will need to install the XModConfig Root Systems and API, as well as the GUI, **but be ready to uninstall them to test compatibility.**

***
## Step 1 // Route #2: Required Mode
=> Your mod *requires* users to have XModConfig - No exceptions. 
**Only follow this step if you are taking Route #2.**

You will need to install the XModConfig Root Systems and API, as well as the GUI.

***

## Step 1 - Completed!

Done? Great! Move onward to the next phase of setup: [2 [Both Modes] Updating your mod to contain XModConfig](https://github.com/XanTheDragon/XModConfig/wiki/2---%5BBoth-Modes%5D-Updating-your-mod-to-contain-XModConfig)