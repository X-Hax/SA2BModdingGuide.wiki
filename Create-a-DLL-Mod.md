If you want to have more control over the game, you can compile a c++ DLL to modify or call the game's own code easily. This tutorial will go through the most basic method to get a DLL running.

Note that if you just want to replace assets or change level geometry for example, you do not need a DLL.

## 1. Prerequisite
You will need Visual Studio Community, you can get it [here](https://visualstudio.microsoft.com/fr/downloads/). In the install configuration, choose "Desktop Development with c++" and continue the installation.

_Note: You only need the toolkit (the latest is v142), the SDK and the debugger._

![GIF showing how to download c++ components into VS](https://user-images.githubusercontent.com/32032763/85238731-4490ed80-b430-11ea-9a9e-d51ab161ccb7.gif)

## 2. Set up the DLL Project

Now we need to create an empty dll.

1. Click on "Create a new project" on the starting page. If there's no starting page, click on "File" then "New project".

![Example of step 1](https://user-images.githubusercontent.com/32032763/85239530-6ab88c80-b434-11ea-9d25-4c84d7922418.jpg)

2. Select the Dynamic Link Library template

![Example of step 2](https://user-images.githubusercontent.com/32032763/85239534-6db37d00-b434-11ea-83bb-60e075896fc7.jpg)

3. Choose a name and a location for your project.

![Example of step 3](https://user-images.githubusercontent.com/32032763/85239537-7015d700-b434-11ea-9e0c-6c5817cb415b.jpg)

Navigate to the location you've chose for the project.
* The folder where the `.sln` file is is called the **Project folder**.
* The subfolder containing the `.vcxproj` files is called the **Solution folder**.

## 3. Set up the mod loader includes

The Mod Loader includes contain the location of a lot of SA2 functions and variables.

1. Open the `programming` folder that is shipped with the [Mod Loader](http://mm.reimuhakurei.net/sa2mods/SA2ModLoader.7z).
2. Copy all files in that folder into your *Solution folder*.
3. In Visual Studio, open `pch.h` or `stdafx.h` depending on your environment, and add `#include "SA2ModLoader.h"`.
4. Build the solution ("Build" in the top panel -> "Build Solution") to check if it works.

If compilation fails be sure that:
* You are compiling in **x86 mode** (top panel)
* That in the properties of your project ("Project" -> "Properties") you are using an existing SDK and toolset.

If it still doesn't work, please tell us on [Discord](https://discord.com/invite/gqJCF47).

## 4. Create the Entry Points

You have everything needed for the dll, now we just need to provide the entry points.

In Visual Studio, add a new cpp file in the "Source Files" filter.

![Screenshot of how to add a cpp file to the Source Files filter](https://user-images.githubusercontent.com/32032763/85241568-82940e80-b43c-11ea-828a-80b1906a3854.jpg)

Name it whatever you want, and then put the code below. 

```
#include "pch.h"
// or #include "stdafx.h" for previous Visual Studio versions

extern "C"
{
	__declspec(dllexport) void __cdecl Init(const char *path, const HelperFunctions &helperFunctions)
	{
		// Executed at startup, contains helperFunctions and the path to your mod (useful for getting the config file.)
		// This is where we override functions, replace static data, etc.
	}

	__declspec(dllexport) void __cdecl OnFrame()
	{
		// Executed every running frame of SA2
	}

	__declspec(dllexport) void __cdecl OnInput()
	{
		// Executed before the game processes input
	}

	__declspec(dllexport) void __cdecl OnControl()
	{
		// Executed when the game processes input
	}

	__declspec(dllexport) ModInfo SA2ModInfo = { ModLoaderVer }; // This is needed for the Mod Loader to recognize the DLL.
}
```

And it is done, you can now build the solution again and it will output a valid DLL.

To test if it works, you can add `ScoreP1 += 1;` in the "OnFrame" function and it will, every frame, increase the score by one.

## 5. Add our DLL to the mod folder

Now the last thing you need to do is add `DLLFile=DLLNAME.dll` to your mod.ini, and move the DLL into your mod folder. The DLL will be located in the Debug/Release folder at the root of your **project folder**. Don't forget to enable the mod in the Mod Manager!

**Important:** If you want to release your mod online, be sure to set the **build mode** (top panel) to `Release`!