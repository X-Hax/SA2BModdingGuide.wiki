This tutorial covers the creation of an empty mod.

You need this for any kind of mod you are making, except if you are using the SA Tools build system (since it will create the mod folder for you.)

1. Open the Mod Manager
1. Click `New...`
1. Fill in the required information.

This will create a folder in the `mods\` folder containing a mod.ini file. Right click on your mod in the manager and click "Open Folder" to open it. This will be your "**mod folder**", where you will do any file replacement you need, place your dll, etc.

Alternatively you can create the folder and mod.ini yourself, here is a list of parameters available to you:

```
Name=
Author=
Description=
Version=
DLLFile=(DLL Mod)
UpdateUrl=(FTP Update)
ChangelogUrl=(FTP Update)
GitHubRepo=(GitHub Update)
GitHubAsset=(GitHub Update)
GameBananaItemType=(Game Banana Update)
GameBananaItemId=(Game Banana Update)
EXEData=(SA TOOLS)
CHRMODELSData=(SA TOOLS)
```

Now you can do one of the following:

* [[Replace a game file|file-replacement]]
* [[Create a DLL Mod|Create-a-DLL-Mod]]
* [[Add Cheat Codes|Create-cheat-codes]]
* [[Add Mod Dependencies|Mod-Dependencies]]