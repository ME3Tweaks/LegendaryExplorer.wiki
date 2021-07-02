In this tutorial I won't be showing you how to create your mesh itself, but here are instructions for import and export from blender. As well as using 2015 UDK Development kit to get your mesh into the UPK format.

For creating your mesh though it is best to import an existing game mesh to know the proper size proportions you need. As well as having a skeleton to assign your mesh to, as well as for making your weights.

# **Blender Import**

this is the [tool](https://github.com/Befzz/blender3d_import_psk_psa) I use for importing the games PSK's
1. extract the tool
2. In blender go to Edit > Preferences > Addons > Install
3. Find io_import_scene_unreal_psa_psk_280.py and click Install Addon
4. Click on the little box to the left of import/export Import Unreal Skeleton Mesh to turn it on. Should get a little tick
5. now in import you should have an import option
6. when importing do not have scale down ticked like the below image (See Figure 01). Otherwise you end up with some very tiny meshes once in game. 

![Step 6](https://i.imgur.com/mD7l6fM.png)
_Figure 01_

Quick Note on the scale of the meshes. So you'll know if you accidentally forgot to untick Scale Down
Look at the blue circle on both images that is the Incorrect Size for making/editing models for Mass Effect.

Zoomed in on the incorrect size

![](https://i.imgur.com/CLNTsEY.png)
_Comparison 01_

Now zoomed out so you can see the correct size, with the small blue circle showing the incorrect size to show a comparison

![](https://i.imgur.com/V8Tkt9a.png)
_Comparison 02_

As you can see there is a major difference. I learnt this the hard way, my edits to Garrus' head ended up with his head being micro in game. Funny but it confused me for awhile as I couldn't see it, so assumed the mesh wasn't working. Then I spotted a little line going from the neck. Looked closer with flycam and there it was micro Garrus head.

# Setting up the mesh UVs/Materials in Blender

So if you have a mesh that only requires one material you can skip these steps and move onto Blender Export
 - Each mesh part that requires a material must have the material assigned in blender
1. Before joining mesh parts make sure their UV's are all named UV0 (see Figure 02)

![](https://i.imgur.com/6N2rMj9.png)

_Figure 02_

3. Its also good to assign each part to their material while they are separate too (see Figure 03)

![](https://i.imgur.com/LlLB885.png)

_Figure 03_

2. So if you have 3 parts before joining and want 3 materials make sure to assign the parts to their material
3. So when you join you will have 1 mesh but still have 3 materials (see Figure 04)

![](https://i.imgur.com/vfriPpL.png)

_Figure 04_

4.  Now you are ready to move onto export

# **Blender Export**

# Export as PSK for meshes with one UV

[this](https://github.com/DarklightGames/io_export_psk_psa) is the tool I use to export as a psk from blender.
1. To install this tool in latest blender unzip the download
2. Go to your blender addons folder mine is C:\Program Files (x86)\Steam\steamapps\common\Blender\2.93\scripts\addons
3. copy and paste the io_export_psk_psa folder into the addons folder
4. In blender go to Edit > Preferences > Addons
5. Type PSK in the search and Import/Export PSA/PSK Exporter should be there
6. Click on the little box to the left of it to turn it on. Should get a little tick
7. now in export you should have an export option
8. when exporting make sure to only have the mesh selected nothing else

# Then convert to UDK using [2015 Unreal Development Kit Direct Download Link](https://www.indiedb.com/downloads/mirror/127947/123/b8a5f41f794b8ae4071306bc5bd3eafa/?referer=https%3A%2F%2Fgithub.com%2FPadme4000%2FPadmes-snippets%2Fwiki%2FHow-to-get-your-meshes-in-the-correct-format-for-import) and where it is [from](https://www.indiedb.com/engines/unreal-development-kit/downloads/february-2015-unreal-development-kit-udk)

1. Drag your fbx or psk into the content browser. If it isn't already open press CTRL + SHIFT + F (See Figure 05)

![Step 1](https://i.imgur.com/7eNTcLl.png)

_Figure 05_

2. An import window will show (See Figure 06)

3. Change Mypackage if you want (See Figure 06)

![Step 2 + 3](https://i.imgur.com/Jj8Yf1Y.png)

_Figure 06_

4. Click on the package name so in this case Mypackage (See Figure 07)

5. Right click on your mesh and go to save (See Figure 07)

![Step 4 + 5](https://i.imgur.com/laeWsS0.png)

_Figure 07_

6. save your mesh (See Figure 08)

![Step 6](https://i.imgur.com/ETM5rMC.png)

_Figure 08_

Now you have your mesh in the correct format for importing into a PCC