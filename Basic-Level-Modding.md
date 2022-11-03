In this tutorial you will learn how to download or create your own map from scratch to import into Sonic Adventure 2. With this tutorial, you will also learn how to take existing Sonic Adventure 1 & 2 maps and update them (which is easier than making a new one). Note that this tutorial will only go over basic level editing including geometry and textures, but does not include how to add objects, enemies, rails, loops, or bosses. For this tutorial, **you do not need to know how to code.** However, if you're interested in learning more and making more complex levels, you will need code, so please join the official X-Hax discord [here](https://discord.gg/gqJCF47) for help.

[Sonic Adventure 2 Level Modding Video Series](https://youtube.com/playlist?list=PLjLHUnxroict_8mOXWpa5Mifoc-xluVXE)

[Video for This Tutorial](https://www.youtube.com/watch?v=eVPPCSMSWr4)

## Requirements
 - [SATools](https://github.com/X-Hax/sa_tools/blob/master/README.md) - A Sonic Adventure modding toolset
 - [Blender](https://www.blender.org/download/) - A 3D editor (BLENDER 3+ REQUIRED)
 - [SA2ModLoader](https://gamebanana.com/tools/6333) - Necessary to load our level
 - [My Level Mod](https://gamebanana.com/tools/10041) - A mod that makes importing levels easier
 - [BlenderSASupport](https://github.com/Justin113D/BlenderSASupport/archive/master.zip) - A Blender addon to add Sonic Adventure support

## Preparation
Before you begin creating a level, you need to prepare the textures you would like to use in your level. Sonic Adventure uses **PRS** and **PAK** files for storing and accessing textures, so to make your textures compatible with Sonic Adventure, the first thing you should do is open SAToolsHub. There, open the texture editor by clicking the icon on the right.

*Note: It's also recommended that you create a project in SAToolsHub for easy access to game files. This will export game textures to more accessible formats, and rip many assets out of the game for you to use, including Sonic's model. For this tutorial it is not required, but very helpful.*

![SaToolsHub Window](https://user-images.githubusercontent.com/80438344/181170528-58752200-03d6-4c40-930c-b39088f2bea3.png)

Each level in Sonic Adventure 2 uses its own texture pack, so to create a texture pack for our level, we will be using the texture editor.

### Creating a Custom Texture Pack

To create your own custom texture pack, select "**File -> New -> PAK**." This will let your texture pack use HD textures. Then, to add a texture, click on the "Add" button on the bottom left, and you can choose any png or jpg to act as a texture. 

![Texture Editor Window, Creating a new pack](https://user-images.githubusercontent.com/80438344/181170567-d8d7b80f-553f-42ac-885c-2717eb46a82a.png)

Once finished, select "**File -> Export Texture Pack**" and choose a place to store your textures.

### Using an Existing SA Texture Pack

To use an existing texture pack, select "**File -> Open**" and navigate to the 'resources\gd_PC' folder in your Sonic Adventure 2 install (*Should be "C:\Program Files (x86)\Steam\steamapps\common\Sonic Adventure 2\resource\gd_PC"*). 

Then, select any file named "landtx##.prs." The ##'s correlate with Sonic Adventure's level IDs, which you can find [here](http://info.sonicretro.org/SCHG:Sonic_Adventure_2/Level_List).

![Texture Editor Window, Using an existing pack](https://user-images.githubusercontent.com/80438344/181170626-01e9f186-28a5-4f3c-aa16-5b26057c5519.png)

Once finished, select "**File -> Export Texture Pack**" and choose a place to store your textures.

## Creating / Editing a Level
Now that you have your textures prepared, you can begin creating a level by opening Blender. If you haven't already, install the SABlenderSupport addon by selecting "**Edit -> Preferences**," then clicking "**Add-ons**" on the left. Then, click "**install**," and select the SABlenderSupport ZIP file that you downloaded. In the addon preferences, you can also add the path to your SATools installation for easy access to SATools, which you can input in the SABlenderSupport addon info in that same tab. 

![Blender, Addon info](https://user-images.githubusercontent.com/80438344/181170719-2bbf1ba3-2ce8-4bde-8504-c8668c124cc7.png)

Once the addon is installed, Blender can now import and export Sonic Adventure files. These files will start with either **.sa1**, **.sa2**, or .**sa2b**, and end with either **mdl** or **lvl**. "**mdl**" stands for model, and is used for characters, enemies, and objects. "**lvl**" stands for level, and stores information about level geometry, start and end locations, texture index (we will see later), and much more.

If you would like to create a new level from scratch, you can begin modeling a level as you would normally in blender. If you're downloading a map from online, you can import it into blender by selecting "**File -> Import**." If you'd like to update or use an existing map, you can import it into blender by selecting "**File -> Import -> Sonic Adv. lvl (.*lvl)**," which will automatically complete the next following steps, making it the simplest choice.

*Note: Sonic Adventure and its modding capabilities are currently limited. Modern maps may not work in ways that you might expect, and depending on complexity, collision may not work correctly.*

### Scaling
Make sure your level is scaled properly! Modern maps imported into sonic adventure 2 tend to be either too small, or too big- so to scale your level, it is a good practice to import the sonic model into your level temporarily to get a good feeling of scale. You can do this by selecting "**File -> Import -> Sonic Adv. model (.\*mdl)**," and importing sonic, which you can find in your SATools project folder, under "*figure\bin\sonicmdl\0.sa2mdl*" (**OPTIONAL**)

![Blender, Scaling your model](https://user-images.githubusercontent.com/80438344/181170758-118861dd-7ca6-444c-9207-cabeebe6e298.png)

If you haven't or don't want to create an SATools project, you can also create a cube to emulate sonic. He is about 5.5 m blender units tall, and 3 m blender units wide and long. The roads on city escape are about 40 m blender units wide, so if you're making hallways, this is a good place to start.

With sonic imported, you can scale your map accordingly by selecting the meshes you would like to scale, and clicking "S" on the keyboard.

### Texturing
In order to texture your level, you need to do so through the BlenderSASupport Addon to make the textures work with SA2. To start, open the addon by pressing N on your keyboard to open the sidebar and clicking "**SA Tools**," or by going to "**Scene Properties -> SA Scene Information**" on the right side.

![Blender,  Addon Interface](https://user-images.githubusercontent.com/80438344/181170794-17031be3-7c0a-4fc9-8777-33bfa05851fa.png)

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
Now that all the hard work is done, its time to play! To add your level into the game, normally you would need some code to import your level into the game, or use some of the new software the SA modding community is coming up with- but until those tools are more fleshed out, I've decided to create a mod for you to make this process much easier (WIP).

If you would like to import your level using the Level Mod, download the mod using the link above to add it into your SA2ModManager. Then, make sure to name your level "**level.sa2blvl**' and your texture pack '**texture.PAK**'. Finally, to import your level, go to your Sonic Adventure 2 mods folder and insert your level and texture pack into the "**My Level Mod\gd_PC**" folder. (*Should be: "C:\Program Files (x86)\Steam\steamapps\common\Sonic Adventure 2\mods\My Level Mod\gd_PC"* ). 

Then, by enabling the mod in the SA2ModManager, your level will automatically replace City Escape- and loading City Escape in game will load your level.

If you would like to import your level by making your own mod (through code), you can use the code [here](https://github.com/X-Hax/SA2BModdingGuide/blob/master/Level%20Editing/Level%20Replacement%20(easy%20method).cpp). This code is also a good starting place to start adding more complex features into your level, which you can do so following the advanced tutorial here (LINK TO BE ADDED).