# Introduction
Welcome to the Basic Level Modding tutorial!

In this tutorial, you will learn how to create a level for Sonic Adventure 2 either from scratch or using a map downloaded from the internet. Using the modding tools listed below, you will create a simple level with custom geometry, textures, and collision. To add more advanced features to your level, such as rails, loops, enemies, and more, please visit the Advanced Level Modding tutorial (Coming Soon).

### Estimated Time: **20-30 Minutes** (It will get faster once you learn)

If you need help at any point in the tutorial, feel free to visit the [X-Hax Discord](https://discord.gg/gqJCF47) and leave questions there.

## Youtube Links
* [How to Create a Basic Level for Sonic Adventure 2](https://www.youtube.com/watch?v=eVPPCSMSWr4)
* [Sonic Adventure 2 Level Modding Video Series](https://youtube.com/playlist?list=PLjLHUnxroict_8mOXWpa5Mifoc-xluVXE)

## Requirements
Please download and install these tools before you start:
 - [SATools](https://github.com/X-Hax/sa_tools/blob/master/README.md) - The Sonic Adventure modding toolkit
 - [Blender](https://www.blender.org/download/) - A 3D editor (BLENDER 3+ REQUIRED)
 - [SA2ModLoader](https://gamebanana.com/tools/6333) - Mod loader that will run our mod
 - [My Level Mod](https://gamebanana.com/tools/10041) - A custom level template mod that makes importing levels easy
 - [BlenderSASupport](https://github.com/Justin113D/BlenderSASupport/archive/master.zip) - A Blender addon to add Sonic Adventure support. (install guide in tutorial)

## Preparation
Before you start creating your level, its important that you prepare the textures that you would like to use in your level. To do this, we will be using the "Texture Editor" included in the SA Tools Hub. In this tutorial, you have two options: if you would like to save time, you can use an existing texture pack that's in the game, or you create your own from scratch. 

Begin by opening the SA Tools Hub, and then opening the "Texture Editor" on the right. Then, move on to the option below you would like to use.

![SaToolsHub Window](https://user-images.githubusercontent.com/80438344/181170528-58752200-03d6-4c40-930c-b39088f2bea3.png)

> **Note:** While optional for this tutorial, you can get access to more in-game assets by creating a "project" in SA Tools through clicking on "New Project." This will rip many assets from the game, such as Sonic's model, existing level files, and more. Also, throughout the tutorial, you will hear terms such as "PRS" and "PAK," which are just proprietary file formats Sonic Adventure uses for textures.

### (Option 1) Using an Existing Texture Pack

To use an existing texture pack, select "**File -> Open**" and navigate to the 'resources\gd_PC' folder in your Sonic Adventure 2 install (*Should be "C:\Program Files (x86)\Steam\steamapps\common\Sonic Adventure 2\resource\gd_PC"*). 

Then, select any file named "landtx##.prs." The ##'s correlate with Sonic Adventure's level IDs, which you can find [here](http://info.sonicretro.org/SCHG:Sonic_Adventure_2/Level_List).

![Texture Editor Window, Using an existing pack](https://user-images.githubusercontent.com/80438344/181170626-01e9f186-28a5-4f3c-aa16-5b26057c5519.png)

Once finished, store textures for blender by selecting "**File -> Export Texture Pack**." Then, to store for use in Sonic Adventure 2, select "**File -> Save As -> PAK.**" Feel free to use whatever names you like.

### (Option 2) Creating a Custom Texture Pack

To create your own custom texture pack, select "**File -> New -> PAK**." This will let your texture pack use HD textures. Then, to add a texture, click on the "Add" button on the bottom left, which allows you to choose any png or jpg to act as a texture. 

![Texture Editor Window, Creating a new pack](https://user-images.githubusercontent.com/80438344/181170567-d8d7b80f-553f-42ac-885c-2717eb46a82a.png)

Once finished, store textures for blender by selecting "**File -> Export Texture Pack**." Then, to store for use in Sonic Adventure 2, select "**File -> Save As -> PAK.**" Feel free to use whatever names you like.

## Creating / Editing a Level
Now that you have your textures prepared, you can begin creating a level by opening Blender. If you haven't already, install the SABlenderSupport addon by selecting "**Edit -> Preferences**," then clicking "**Add-ons**" on the left. Then, click "**install**," and select the SABlenderSupport ZIP file that you downloaded. In the addon preferences, you can also add the path to your SATools installation for easy access to SATools, which you can input in the SABlenderSupport addon info in that same tab. 

![Blender, Addon info](https://user-images.githubusercontent.com/80438344/181170719-2bbf1ba3-2ce8-4bde-8504-c8668c124cc7.png)

Once the addon is installed, Blender can now import and export Sonic Adventure files. These files will start with either **.sa1**, **.sa2**, or .**sa2b**, and end with either **mdl** or **lvl**. "**mdl**" stands for model, and is used for characters, enemies, and objects. "**lvl**" stands for level, and stores information about level geometry, textures, and much more.

If you would like to create a new level from scratch, you can begin modeling a level as you would normally in blender. If you're downloading a map from online, you can import it into blender by selecting "**File -> Import**." If you'd like to update or use an existing Sonic Adventure map, you can import it into blender by selecting "**File -> Import -> Sonic Adv. lvl (.*lvl)**." Importing Sonic Adventure levels also automatically completes a few steps, making it an easy option.

> **Note:** Sonic Adventure and its modding capabilities are currently limited. Modern maps may not work in ways that you might expect, and depending on complexity, collision may not work correctly.

### Scaling
Once you've created or imported a level, its time to scale it! Compared to Sonic Adventure 2, Modern tend to be either too big or too small- so to scale your level, you can create a model cube to help visualize how big Sonic is. So create a cube, and make the dimensions 3m long, 3m wide, and 5m high. Then, to scale your level, select all the meshes by pressing "A" on your keyboard, and scale by pressing "S" and moving your mouse.

![Blender, Scaling your model](https://user-images.githubusercontent.com/80438344/181170758-118861dd-7ca6-444c-9207-cabeebe6e298.png)

> **Optional:** Sometimes, for a more accurate picture, people prefer importing Sonic's actual model into the level, which is ripped when you create a project in SA Tools. To do this, select "**File -> Import -> Sonic Adv. model (.\*mdl)**," and import Sonic, who should be under "*yourprojectfolder\figure\bin\sonicmdl\0.sa2mdl*"

> **Note:** To give you a better sense of scale, the roads in City Escape are about 40m wide, and with a full jump, Sonic can just barely get on top of a cube that's 25m high.

### Texturing
To texture our level, we're going to use the "SA Tools" blender side menu. To open it up, press "N" on your keyboard, and click on the "SA Tools" tab.

> **Optional:** Increase your blender render distance by opening the "View" tab and changing the "End" value to a higher number. Helpful for big levels!

![Blender, Addon Interface](https://user-images.githubusercontent.com/80438344/181170794-17031be3-7c0a-4fc9-8777-33bfa05851fa.png)

With the SA Scene Information Tab open, you can import a texture pack by opening "**Texture List Info**," clicking a hidden arrow on the bottom right, and selecting "**Import SA Tex file**." Once there, find and open the texture pack folder you created, and open "**index.txt**."

![Blender,  Import texture pack](https://user-images.githubusercontent.com/80438344/181170825-094f42e1-15a3-48d7-aa4a-15ce7c4d3d78.png)

Then, if everything worked, you should see that a list of textures was created. **Before moving on to the next step**, while you are still in the "SA Scene Information" tab, **make sure the "Enable Level Tools" checkbox is clicked**- this will help us set collisions later.

Note, textures will be set based on their ID in the texture pack index, rather than on the texture name- so it'll be important that you look back at the texture list to find the ID of the texture you want, or by looking back at the index.txt file in your texture pack.

To apply a texture to a part of your level, select a mesh in blender that you would like to texture. Then, on the right side, click the red ball which stands for "**Material Properties**." Once there, hit the "**+ new**" button to create a new material for your mesh. To apply the texture we want, open the "**SA Material Properties**" window and **input the index of the texture you would like to use inside the "Texture ID" box**. Once you've set a texture for one mesh, you'll then be able to reuse previous materials for new meshes clicking the white ball, and selecting a material you've already made from the list.

*Note: Mass applying textures can be made easier with the Quick Edit Menu. Read further in the tutorial for more information.*

![Blender,  Apply texture to mesh](https://user-images.githubusercontent.com/80438344/181170861-0c8d88ef-3f49-43e0-a970-9639bd97a4d3.png)

To see your textures in action, **go to the top right of your level editing window**, and **click the arrow shown in the picture**, next to the white spheres. Then, under "**color**," choose "**texture**," and your textures should show! If not, go back to the SA Tools addon and under SA Scene Information, click "Update Materials," and that should update all the materials in your level with the proper textures.

![Blender,  Render textures](https://user-images.githubusercontent.com/80438344/181170885-5233b094-d88b-4370-99f1-db370bd140b7.png)

### Setting Collision
Now, to make your level work in game and let sonic move and jump on your level, you need to set collisions through the SA Tools addon. To do that, press "**N**" to access the sidebar, and once there, find the "**Quick Edit**" menu. The Quick Edit Menu is designed to help you edit the Sonic Adventure properties of meshes quickly and effectively, including setting many important flags, textures, and more!

![Blender,  Quick Edit Menu](https://user-images.githubusercontent.com/80438344/181170922-be3808c7-2d49-461e-8665-335b14cb03f9.png)

***How to use the Quick Edit menu:** To start, open any of the three sections in the quick edit menu (Material Quick Edit, Mesh Quick Edit, and LandEntry Quick Edit) to view all the possible configuration options. Then, once you've configured the settings you'd like, select the meshes you would like to apply your settings to, make sure that the checkboxes next to the sections you would like to apply are enabled like in the photo, and then hit the big "**SET**" button to set your properties on all of the meshes you've selected.*

**To apply textures,** you would open the "**Material Quick Edit**" menu, and input your desired texture id into the 'texture id' box. Then with your meshes selected, hit the "SET" button to set your textures (you may need to hit the 'update materials' button in the 'Scene Information' tab to view the changes).

**To apply collisions,** simply enable the "**LandEntry Quick Edit**" section, select your meshes, and hit "SET." This works because by default, the 'visible' and 'solid' collision flags are enabled in the LandEntry section for easy collision setting.

If you are having trouble with selecting multiple meshes at a time, you can always use the mesh selector on the right side of the page, which makes selecting entire maps much easier.

***NOTE IF YOU DOWNLOADED A MAP FROM ONLINE:** Some online maps can come as one big mesh, but SA collision works better given separate pieces. So, you should split your map into more pieces. You can do this by selecting the meshes you would like to split, and going into the "edit" mode in blender, and pressing "P" on the keyboard. Then, in the menu, you can split your pieces by material, selection, or loose parts. Material split can work well if you've already assigned textures, but if not the other methods should work fine too. Then, make sure you re-set your meshes' collisions using the steps above. You can see if a given mesh has collision or not by checking the "LandEntry Properties" tab in the SA Tools addon, and opening either SA1 or SA2 Landtable flags.*

### Export Map
Once you're done creating, scaling, texturing, and setting collisions for your map, you're almost ready to export! 

The last thing you need to do is make the geometry compatible with the SA2 engine. You can do this by **selecting all meshes**, pressing "**ctrl-a**" on your keyboard to open the "**Apply**" menu, and clicking "**All transforms**."

![Blender, Apply menu](https://user-images.githubusercontent.com/80438344/181680943-b0035c99-0127-4019-921e-18bc2277de17.png)

Then, with all meshes still selected, **right click** anywhere to open the "**Object context**" menu, and clicking "**Set Origin -> Origin to Geometry**."

![Blender, Object context menu](https://user-images.githubusercontent.com/80438344/181681110-8354ae67-f226-4266-a96f-2006d71212e1.png)

Finally, you're ready to export! So, select "**File -> Export -> SA Formats -> SA2B level (.sa2blvl)**." This level file will store all the meshes, texture indexes, and collisions of your level, but won't store things such as what texture pack the level will use, Sonic's start or end positions, as well as enemies. These will be added in a more advanced tutorial later, but just know through our mod you will be able to set a spawn location for sonic anyway.

![Blender,  Exporting your map](https://user-images.githubusercontent.com/80438344/181170947-6b1dea73-efeb-4ddf-be5c-bc0aaf706447.png)

## Making Your Level Playable
Now that all the hard work is done, its time to play! To add your level into the game, you have two options: either 1, code your own mod, which you can learn how to do [here](https://github.com/X-Hax/SA2BModdingGuide/wiki/Create-a-DLL-Mod) with code examples [here](https://github.com/X-Hax/SA2BModdingGuide/tree/master/Level%20Editing), or two, you can use "My Level Mod," a tool I built specifically for this tutorial that makes importing levels into Sonic Adventure 2 easy and code-free. 

To import your level into Sonic Adventure 2, make sure you download "My Level Mod" from GameBanana using the link in the 'requirements' section, and make sure that it's extracted and inside of your Sonic Adventure 2 'mods' folder (*Should be: "C:\Program Files (x86)\Steam\steamapps\common\Sonic Adventure 2\mods\My Level Mod"*). Then, all you need to do from there is simply drag and drop your sa2blvl and pak files into that mod folder, and run the game twice with the mod applied! The mod will automatically move the files into the correct spot for you. If you'd like to customize your level or add features, you can do so through the included 'level_options.ini' file.

By default your level will replace City Escape, and to play your level, all you need to do is load up City Escape. If you'd like to learn more about what's possible with My Level Mod, you can check out the wiki [here](https://github.com/J-N-R/My-Level-Mod/wiki).

And with that, you're done! You can now play with your level in Sonic Adventure 2. If you chose to use My Level Mod, you can simply rename and edit it to be your own mod, and republish it to share with friends. If you would like to learn how to add rails, loops, enemies, and more, please see the more advanced tutorials. (Currently WIP)