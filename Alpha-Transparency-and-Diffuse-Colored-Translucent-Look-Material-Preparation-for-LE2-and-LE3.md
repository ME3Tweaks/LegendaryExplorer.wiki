Firstly I would like to thank Padme, ThaliaGrace, Munchfly, and Khaar for helping me on this material madness of a journey. Also special thanks to Padme for giving me permission to use her [Padme's Cabin Additions and Memorials (LE3)](https://www.nexusmods.com/masseffectlegendaryedition/mods/631) mod to show example pics of how alpha transparency and translucency materials work with static meshes.

If you’re someone who ported Sims stuff, then chances are you’ve come across meshes that are actually painted on, then you either had to do uv editing or gave up because it was too much work. Or perhaps you have a mesh with perfect lace diffuse but you don’t know how to make it work in the game. Or maybe you just wanna take advantage of the alpha layers’ powers to turn the mesh into your wished shape. Like making leaves from a rectangle. Maybe you just wanna do a see through outfit, a colored transparent pic frame. There are a lot of things one can do using alpha layers or just diffuse/colored translucency. In this guide I'll be showing you how to use the materials so that you can make it happen. There will also be preparation of 4 pccs, 2 for each game, that contains the prepared materials. So that you can just clone it from the pccs and maybe change some settings to your liking if it’s needed. For anyone who wants to just get the templates i prepare in this guide, you can download them from [here](https://mega.nz/file/P0cDiSoA#90Uw-F2DZQG3e5uYvjJvMcr1HzGZW7hrDqma6EgerOM) then skip the creating the pcc sections in the guide and read the parts for scalar and vector parameter values to understand what the properties do. 

Let’s start with the Alpha transparency for le3.

# Alpha transparency for LE3

## Creating the pcc and cloning stuff for Alpha transparency (LE3)

Let’s first open Legendary Explorer Nightly from ME3Tweaks.

![me3tweaks_lex_smaller_image1](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/84fbf178-5d7e-4703-8993-1dc0cb2db88c)

Then open Package Editor from the Core Editors section, then once it’s opened click File-> Create new -> New empty package from it like in the pic:

![image2](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/b01ba983-73fb-458f-9d63-028dc31adfde)

Make sure you choose LE3 and click ok. It will ask you a name. I would suggest calling it something like **BIOG_ALPHA_** or just something that contains ALPHA in it so that you’ll know what it does. Then save it to a proper folder for it so that you don’t lose it later on. 
Now that we have an empty package file we’re gonna start cloning stuff into it. For that let’s go back to Legendary Explorer and open Asset Database from the Utilities section.

![image3](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/035b05bd-08de-4be1-8c31-8289545256ac)

Firstly let’s make sure you’re in the LE3 section from the database menu.

![image4](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/0e655fb9-e0d1-4705-ada4-9e620f04b74c)

If this is the first time you’ve opened the Asset Database, then it will need to create a database. That might take 10-20 minutes depending of your installed mods and your pc speed. Once that is done we can finally start searching for the stuff we need to clone to our new pcc.
Now let’s go to the Materials section at the top and search "**sushi**" on the search bar at the top right and click to **Placeable_Trans_MM** that comes out.

![image 5](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/5f962c65-a696-4862-a171-621fe293be6b)

You would see a list of stuff coming up in the usages section on the right when you do that. We want something that is in the base game and not related to any other mod file so we’re gonna right click on pcc that is shown in the pic and choose open usage.

![image6](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/ca711b5d-0588-41c6-b558-8b642be97ac9)

When you do that, this will open up:

![image7](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/fa88967b-25af-435c-a216-2cd8c6beb739)

What we need is the **Sushi01_MAT** that is below the one selected. So we’re gonna put our new pcc and this one that is opened up side by side and drag the **Sushi01_MAT** to our pcc. Make sure you drag it on top of the **BIOG_ALPHA.pcc** that is at the top. The name could change depending of what you gave it. It will ask us how to clone it, we need to choose Clone all references.

![image 8](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/efa72aea-8afc-46fc-93b3-48849aaeeb7b)

This is how our pcc should look like now:

![image 9](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/e098c03b-9701-4f51-998e-bbd9137e1ed4)

While we need the material, we actually won’t use its own diffuse, spec, and normal files so we’re gonna clone them from elsewhere. The reason we’ll do that is because Sushi material has a tendency to show the diff in very low quality unless it uses a diff file with bc_7 format which is a much better compression type. We also want spec and normal files in proper quality so that alpha doesn't show weird artifacts and such. High quality of the actual file we’ll import and the format of the place we’ll import into is one of the most important parts of making an alpha material work right. So I would also suggest up-scaling your diffuse file along with its alpha layer if it’s not at least 2k, though 4k is much more preferable in this case as well.  
So since we’ll clone other files into it we’ll make our empty folder inside the pcc. For that let’s right click **BioApl_Dec_Sushi01** and choose clone.

![image10](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/5c8b27e6-d324-4c25-a9da-4005cbfcd6bd)

This will make a new empty folder for us. 

![image 11](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/f2c6f270-557a-4f5a-baf4-cbc999df9550)

Now let’s fix its object index and rename it. First let’s choose 1 on the object index and change it with 0 then choose the Object Name and rename it to something like “**ALPHA_**” this way when you clone it from this file to another, you can add the name of your mesh and such to the end of the name and make it unique. Once you write the new name click enter, then a new pop up will come out.

![image 12](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/80d6a0f1-723b-4228-9cc8-976cab6f7e70)

Press OK then save all the changes by clicking the button at the bottom.

![image 13](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/e7481e72-4b56-4d4b-b706-566665d586be)

There is one other setting you need to change on the new folder and that's the forcedexport on the ExportFlags. So make sure to untick that like this:

![image 93](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/afe5ae7c-3949-4d82-878c-16fa50001a54)

Now that we have a new clean folder, let’s carry our sushi material into it and rename that one as well. To carry the **Sushi01_Mat**, choose it then click on the Link on the right side and choose the new folder we made. Then save it like before and you’ll see that it is carried over.

![image 14](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/053f4f52-1153-48e7-ae8e-f812504a7ae8)

Let’s change the name of the material like we did before so it will be more unique. I would suggest calling it something like **ALPHA__MAT**. That way you can put a more unique name between the _ _ later on. I would suggest carrying the **Placeable_Trans_MM** file from inside the **BioApl_Dec_Sushi01** folder. No need to change the name of that one since we won’t be doing any changes to it. So in the end this is how your pcc should look like:

![image 15](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/7db13114-4253-4b21-b0a6-7cb25466df12)

As you can see from the BioApl_Dec_Sushi01 folder we need a norm, spec(msk3), and a diff file. So let’s go back to the Asset Database. This time we’ll go to the textures tab. Let’s write **Detail_Norm_01** to the search bar. Only two textures will come out. We need the one with the 2048x2048 one.

![image 16](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/f4a8d77b-be1a-4683-8311-ad643ef72aa6)

So let’s click that one, if it’s not already clicked and you’ll see there are two SFXGame.pcc files come up in the usages side. Let’s right click to the first one like before and choose open usage.

![image 17](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/c7c5da28-3b45-477f-bbf4-0c0a98a8db3f)

This is how it will look:

![image 18](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/22a0c077-f061-442e-a883-73c1b9e11826)

Now let’s clone the **Detail_Norm_01** into our pcc, inside the new folder we made. Choose clone all references when it asks.  Let’s do this cloning again. Because we’re gonna need two of them. So this is how our folder in the pcc should look like afterwards:

![image 19](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/353fdd64-86c6-478d-bbfe-c50f6a8c3df5)

Let’s choose the first one. We’re gonna convert this into a diff file. Let’s first change its name to something like **ALPHA__Diff**, so that you could add your unique name into the middle like before and save it. Then let’s go to the **properties** section.

![image 20](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/4c0d8f5a-dd53-47eb-8285-3654ae0c2331)

Since this is originally a normal file we need to change some settings to make it a diff file. First let’s choose the SRGB file and make it True from the top. So choose True and press Set.

![image 21](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/c0e4e3f3-c64d-45a7-9e77-a5f80091ee87)

Then we need to change the CompressionSettings. So we’re gonna select it and change it to TC_BC7.

![image 22](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/1beb5aa6-4d7d-488a-aaa0-202203cb821f)

Afterwards we need to change the LODGroup to TEXTUREGROUP_Character_1024.

![image 23](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/faf43499-b6eb-4f77-9ece-40cbc54af687)

Ok our diff file is ready. Now we’re gonna check the other normal file. We’re gonna use that as our new normal file so only thing we need to do is to change its name. So let’s call that something like **ALPHA__Norm** and save it. 
Only thing we need right now is a spec file. So we’re gonna go back to the Asset Database. While we went with BC_7 format for both diff and normal files, we’ll go with DXT5 for our spec file. This is because the spec file might have some issues with BC_7 format.(Thank you to Khaar for this info.) For this spec file we’re gonna use the Spec file of N7 dress. So in Asset Database, first we’re gonna make sure we’re in the Textures section then search “**cthk**” in the search-bar. A lot of stuff will potentially come out in the textures section. So make sure to scroll down to the selected one in the pic:

![image 24](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/629fd873-d1b3-4764-b262-d42a0b804925)

In the usages section make sure to right click BIOG_HMF_ARM_CTH_R.pcc. Then choose open usage like before.

![image 25](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/079b986b-8cc1-4f38-a103-a4ae16c54176)

You’re gonna see something like this. Then drag it to our newly made folder in our new pcc like before and clone all references.

![image 26](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/e342adae-6057-4e57-9d1c-76668bbe7da9)

Make sure to rename it to something like **ALPHA__Spec** afterwards. Your pcc should look something like this now:

![image 27](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/dd668172-1353-49c1-b2ed-0765b91b194e)

Now that we cloned everything that is needed we’re gonna start changing the settings of the alpha material so that we can use it properly. First thing we’re gonna do is to link our new textures to our material. So select the Alpha material and make sure to choose the Properties section on the right.
We’re gonna start modifying the **TextureParameterValues** section first.

## Preparing the Textureparametervalues for pcc (Alpha transparency LE3)

![image 28](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/b679709c-4586-4eb0-ad49-fd27733d7069)

We need to make sure our new texture files are referenced here. Click the arrow next to the **NormalMap** which will expand the section. You can see the **ParameterValue** which points to the old Norm file. That is the section we’re gonna change. Click on it and you’ll see section come up at the top with a Set button. 

![image 29](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/a5de1494-a2a1-4dc7-9fce-8b53e9663575)

Click on the drop-down and choose our new Norm file from the list. Then make sure you set it. Do the same for spec and diff files. For the reflection cubemap, we’re gonna set it to class so it doesn’t affect anything. This is because we don’t need a cubemap for our material. Cubemap would make it unnecessarily shiny.  This is how your **TextureParameterValue** section should look like right now.

![image 30](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/7b0efe73-86d8-47d5-bfb9-e5713796a2ab)

Before we move to the **ScalarParameterValues** section let’s go to the **Binary Interpreter** section from the top sections.

![image 31](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/fce22eed-a98a-42cc-baee-2a4a0f81966b)

As you can see **uniformexpressiontextures** sections still shows the other norm, msk, and diff textures. We need to change them as well. To do that click on 4th entry, the one that shows the norm one and you’ll see a number with Set section come out at the top. (If it doesn't come out, then first click uniformexpressiontextures then re-click the norm one.) This is the index number of the original sushi material norm. Check the index of your new norm on the tree view at the left.

![image 32](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/081f5a08-4a9c-4f5e-a367-aaf8407105b6)

As you can see the one we want is 21. So replace 3 with 21 and press set. Do this for all the others. The order does matter so make sure they’re all replaced with the right ones. This is how they should look afterwards:

![image 33](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/b4e69083-c568-4eb3-9900-d3f7aa094bcd)


## Preparing the Scalarparametervalues for pcc (Alpha transparency LE3)

Now let’s go back to the properties and to the **ScalarParameterValues** section. There is only **WhiteRange** in this section. I have tried this in its original value 500 and with 0. I haven’t seen any difference between them. So i would suggest putting something like 50 there as value.  
Before we start checking out the **vectorparametervalues**, make sure that "show color wheel" is enabled like in the pic:
 
![image 34](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/b8cc6515-f8ec-483b-aeed-cd414e0e9fee)


## Preparing the Vectorparametervalues for pcc (Alpha transparency LE3)

Now let’s start looking into the **vectorparametervalues**. As you can see there are 3 different items in this. 

![image 35](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/dad98ebe-fc1e-46c0-8f40-2bc56023a9c4)

The colors you will choose in this section depends on what you want your mesh to look like. If you just want to use this material like a regular one and show a matte look that uses your own spec texture to give a different effect then just set them all to black. You can do that by clicking on the color dropdown and selecting black like this:

![image 36](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/3fab7f56-c71f-4720-9838-fb7291097260)

But maybe you wanna take advantage of sushi material’s reflection effects and want your mesh to look shiny and reflective. 
CubeMap_Mixer basically affects the shining aspect of the material. The darker it is the lesser the shine is. So if you were to choose it fully black then it won’t shine at all and it won’t show the reflected color either.  
Reflection color changes the color your diff reflects. I would suggest choosing the Simple Specular Color similar to the reflection color you chose to enhance the look a bit. 
Example pic of a usage of Alpha material when you choose all three of the colors black:

![image 37](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/383ced48-37b8-4664-9425-80310c491522)

You can see how the alpha layer works after all the work we’ve done and how it looks matte due to the colors we choose. Now let’s see how it looks when we try some shining/reflection stuff.
For this one I chose MediumVioletRed from the standard section of the color selection for both Specular color and Reflection Color. For the cubemap mixer i chose the same color but then i went to advanced section and made it a bit more darker. This is how it looks in the game:

![image 38](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/144ee084-2a8a-4ae4-946e-1b5eec6fbb2c)

So if you want to use the reflection look i would suggest tinkering with different colors and find the one you like which would change depending of the actual diffuse color. 
But for the new pcc purposes i would suggest setting them all black so that you can change the colors after you clone the new ALPHA_ folder we prepared. 
You don’t need to worry about the old sushi texture files in the pcc since we disconnected them from our material. So the next time you wanna use Alpha material look for your mesh you can just clone ALPHA_ from our pcc to your new one and clone all references. The old textures won’t follow you there. 
Picture of how a lace diffuse works with this material:

![image 39](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/8d48c6f8-b3fa-4931-a990-0734655b9f6f)

Picture of how a static mesh works with this material (Thank you to Padme4000 for giving me permission to post this, mesh belongs to [Padme's Cabin Additions and Memorials (LE3)](https://www.nexusmods.com/masseffectlegendaryedition/mods/631) which i highly recommend)

![image 92](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/c1e3d3d0-6f7e-49cc-83d3-b41fe857162b)

As a final note I would also suggest using tga 32bit to save your diffuse files. Though you should stick with png for spec and normal files. 

This is how the LE3 version of the Alpha material works. Now we will start working on the LE2 version of the Alpha material. 

# Alpha transparency for LE2


## Creating the pcc and cloning stuff for Alpha transparency (LE2)

Let’s start with creating a new pcc file like before. Make sure to choose LE2 this time when it asks. Let’s call it **BIOG_ALPHA_** like before. 

Now it’s time for asset database part. We need to switch to LE2 database.

![image 40](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/3f6f8c92-237e-4c0a-a322-e00c41e6935c)

Choose the material section and search **DebrisShip01_Girders_mat**. Only one material will show up. 

![image 41](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/e40fe97e-c2a0-430d-baad-996a6746844a)

On the usages part let’s right click 102Village one and choose open usage.

![image 42](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/37a145f3-297b-43bb-996c-4bc75f887459)

Now let’s drag the selected material to our new pcc, clone all references, and save it.

![image 43](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/4174c5d5-9e6e-4242-93f1-6c407197adef)

Your pcc should look like this:

![image 44](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/f4623178-4727-4434-a240-1641d0f5e45a)

Now let’s clone **BioApl_Ind_DebrisShip01** so that we can create a new folder like we did with le3. Then like before we’ll make the index 0 and change the name to **ALPHA_**. Don't forget to untick the forcedexport on the ExportFlags like this:

![image 93](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/afe5ae7c-3949-4d82-878c-16fa50001a54)

Now that we have a new folder we’ll move our new material to it using the **Link** and rename it to **ALPHA__mat** and save it. As you can see from the Materials folder this material only uses Norm and Diff textures which is a disadvantage if you needed a spec texture, not an issue if you just wanted a matte look though. So if you need armory/leathery look a spec would give, then i would suggest to separate the parts that need the alpha layer to another material slot on blender or whichever 3d modeling program you use. That way you can have it both ways. 
Going back to textures at hand, if you were to check the properties section of the norm and the diffuse you would see that norm has the pf_bc5 format and the diffuse has the pf_dxt5 format. While the format of the norm is good i would still suggest cloning a pf_bc7 format for both of them. 
So let’s go back to the Asset database, this time for texture cloning. Let’s choose the Textures section at top this time and search **AmmoCase**.
You’ll see three textures come up. We need the norm one since it’s bc7. 

![image 45](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/a9ddf5b4-23f9-4981-bbe1-c70c8f7329ff)

Let’s click on the Norm one and right click on **BioD_Arrvlvl3_00.pcc** that is at top and choose open usage.

![image 46](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/107ea413-1970-4e48-bc93-c5424f293977)

This should open up:

![image 47](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/dd8a103e-a7ab-4b62-a959-70985ca53e67)

Now we’re just gonna drag the norm file to our new ALPHA_ folder. Choose clone all references when it asks. Drag it twice so we’ll have a file for both normal and the diffuse. This is basically how it should look now:

![image 48](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/ec193352-fd06-4c05-8f83-b5ce17398230)

Let’s start with the first one. First we’ll change its name to ALPHA__Diff from the metadata section and save. Then we’ll go back to the properties part.

![image 49](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/b60b060c-372d-4188-9b62-7ea73dc12723)

We need to change the **compressionsettings** and the **lodgroup** like we did for le3 stuff. So click on the **TC_NormalmapBC7** and choose **TC_BC7** then set. Then click on the **lodgroup** and change it to **TEXTUREGROUP_Character_1024** one. Now we’ll change the **SRGB** to **true**. Our diff file is ready. For the normal texture, all we’re gonna do is to change the name to **ALPHA__Normal** then save it. 
All that is left now to link our new texture files to our material. As you can see there is no section to do that from properties that’s because this material uses only the **Binary Interpreter** section to do that. 

## Preparing the Textureparametervalues for pcc (Alpha transparency LE2)

![image 50](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/abf7f895-521a-4395-b464-707a438c57da)

We only need to change the Norm and Diff indexes here with our new ones from here:

![image 51](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/3a8c30f8-2934-411b-b166-2ab272cab157)

This is how it should look like afterwards:

![image 52](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/cc15c5e8-d12e-45e4-9e95-8781d7ed6326)

And that’s it. You can now use this material for Alpha stuff. Here is pic of how the material works in the game:

![image 53](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/e3bda785-8fb2-4dc4-a828-ae09435ce956)

This concludes the ALPHA material guides for le2 and le3. Now it’s time for the translucency stuff.

# **Diffuse/Colored Translucent Look Material**

While the alpha material for both games work quite well for the visibility aspect of the alpha layer, it does not work for the translucent part. So you cannot use it to give low opacity to some parts of the diffuse through the alpha layers. The materials i will be talking about also does not use that aspect of the alpha layer. But it gives us a way to handle the opacity value of the whole texture through the material. 

# Diffuse/Colored Translucent Look Material for LE3


## Creating the pcc and cloning stuff for Translucency (LE3)

Let’s start by creating a new pcc like always. Make sure you choose LE3 when it asks. Let’s call it **BIOG_TRANSLUCENT_**. Now we’re gonna go to Asset Database for LE3 and search for our material. So make sure you’re in the le3 database, go to material section, and search for “**me3_transparent_mm-costics**”. Only one material will come up.  Right click to the first one like in the pic and choose open usage:

![image 54](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/dbb97d3b-f901-49dc-ae61-e1cec4d62dd4)

This is gonna come out:

![image 55](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/3697d25e-ce6a-4353-9075-b0c589b7503b)

Right click to the material and choose find references:

![image 56](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/6a28c3c2-f836-498f-8169-fce4ca9e7c84)

It should show this:

![image 57](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/6240c108-e7e5-4312-b416-6a5581ae4a69)

Double click the material that came up and it should lead you to it. 

![image 58](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/38fd3cf8-7bfe-4291-9da8-b296d2cb2922)

This is the material we need to drag to our newly made pcc. Make sure to choose clone all references when it asks. 
The look of our new pcc:

![image 59](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/9e757f4c-361a-4a83-a83f-7b261fa42014)

If you check the properties section of the textures this material uses, you’ll see the normal has bc7 format while the other have lower format types. So we’re gonna use this normal and a variant of it as a diffuse with some tweaking and clone the n7 material spec for our new spec. Let’s first rename **BioT_Citadel_Int** folder into **TRANSLUCENCY_**. Don't forget to untick the forcedexport on the ExportFlags like this:

![image 93](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/afe5ae7c-3949-4d82-878c-16fa50001a54)

Then take the diff file outside through **metada**, **link** section. If we choose **Class** through the link then it will be taken outside. Now let’s go back to our norm file. Before we do anything let’s go to its **properties **section and choose **None** on the **MigGenSettings** which is currently **TMGS_Sharpen7**. This is so that our norm or diff doesn't have unnecessary sharpening. 

![image 60](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/bbc9b69e-f100-453a-a482-ef78808e76a4)

Now let’s clone our norm file so we’ll have two of them. Just right click it and choose clone tree. Now we’re gonna start renaming them and preparing the diff file. Let’s go back to the first norm on our tree and rename it to **TRANSLUCENCY__Norm** and save it. Now we’ll go to the second norm file and rename it to **TRANSLUCENCY__Diff** change its **index** to 0. Now we’ll go to the properties section to remove any normal settings. There are 3 settings to change:

![image 61](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/a9d169c6-39c3-4a5b-97ab-5152157448c0)

Let’s change **SRGB** to true, **CompressionSettings** to TC_BC7, and the **LODGroup** to TEXTUREGROUP_Character_1024. Then save it. Our diff file is ready.
Now we need our spec file so we’ll go back to the Asset Database for LE3, go to textures section and search for **Cthk**. Choose this one:

![image 62](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/7b27baaa-b394-4a12-a8c9-f9e91cede8f2)

Right click to the one in the pic and choose open usage.

![image 63](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/77a9ada4-e9f1-4a3f-b71a-2c8050bee75b)

Now we’re gonna drag the spec file it shows us to our **TRANSLUCENCY_**folder and clone all references and save it. Then we’ll rename our spec file to **TRANSLUCENCY__Spec** and save it. 
Our material file is still in the root folder so we’ll carry it in our folder and rename it. We’ll carry it through the **link** section on the metada like always. Then rename it to **TRANSLUCENCY__MAT**.
This is how our folder should look like now:

![image 64](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/24afe11f-e528-4e15-9431-d0e62bbc2a2b)

## Preparing the Textureparametervalues for pcc (Translucency LE3)

Once that is done we’ll start linking our new textures to our material.
Let’s go to the properties section of our material and expand the **textureparametervalues**. It currently looks like this:

![image 65](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/f8a5607f-3e03-4766-b5b6-de598e64461b)

Now we’re gonna change the diffuse and spec with our new textures. No need to touch the normal file since that’s already properly linked.
For the rest of them we’re basically gonna expand them all and change the parameter values to our stuff. Then we’ll go to the cubemap and make it null by changing its parameter value to 0 Class.
This is how it should all look like now:

![image 66](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/b4fa8821-30f2-41e7-bc18-6423ca8cbc21)

Now we’ll open the **binary interpreter** to change the texture values there. This is how it should look like:

![image 67](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/d2fe9072-446f-43be-99a3-b3a0986bffe8)

We’re gonna change the last entry with our Diff index.
How it looks after we change it:

![image 68](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/2ce7f55d-f9b9-4a11-b637-26f3ba20244f)

Now there are two other values that need to be changed, those our 1,2, the distortion and the water caustic one. Those two give a water effect to the diffuse which we obviously don’t want. The distortion one can be made null by setting it to 0. Unfortunately the water caustic one becomes a ball of light when we make it null or if we link it to a fully black texture. Thankfully there is a way to trick it. We’re gonna go back to our Tree view on the left and clone our diff.  Just right click to it and choose clone tree. Then change its name to **SMOOTH_FX** and make its index 0. Now we’re gonna open our favorite paint program whether it's Photoshop, Gimp, or Paint.net. What we’re gonna do is to create a new **128x128** black image. Then we’re gonna choose a solid brush type and make its size 1 pixel. For color we’re just gonna choose a grey color. Then we’re gonna go to the top left of our new image and paint one dot there. So it will look something like this:

![image 69](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/0a6f3731-ad04-46fc-a345-afbe7058e49c)

Then we’re gonna name it something like **smooth_fx_drop** and save it as png. Now that we have an image to import we’ll go back to our pcc and go to the texture tab of our **SMOOTH_FX** file. We’ll press import from file and i would also suggest choosing package stored for this one texture since we would always use this one for it. 

![image 70](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/1f561139-50cd-4b78-8cf8-5d106460c1cc)

Press OK and choose our newly made texture from the explorer to import then save it.
Now we’re gonna have to link it on the **binary interpreter** of our material. So we’re gonna change the index of the distortion one to our new image index. This should be the final look of the **uniformexpressiontextures** section:

![image 71](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/8f889fe4-9201-412d-98cc-6a8faf72ddd4)


## Preparing the Scalarparametervalues for pcc (Translucency LE3)

Now that we linked everything we can go back to the properties and expand the **scalarparameter** values.

![image 72](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/32b5f3c4-a3c9-478c-96e1-10e7a503129f)

We’ll leave the base mat tiles as they are, since we don’t wanna change or do any tiling of the texture and this makes it use it as normally. 
Spec_Pwr doesn't seem to affect much but i would suggest setting to 0 to avoid any unnecessary effects. 
**Opacity **is the most important parameter of this material. Since it’s basically the reason why we’re using it. The lower the value is more see through your mesh will be. So just try different values and see which one matches your wishes for the mesh best.
Now let’s move to the **vector parameter** values section.


## Preparing the Vectorparametervalues for pcc (Translucency LE3)

![image 73](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/9306af14-e7f2-4858-8af0-40309d6a0ba2)

Diff_tint is basically the only value that could change depending on how we want our mesh to look like. We’re gonna set the other ones so that they don’t affect our mesh and make it unnecessarily shiny.
For that we’ll set Spec_RGB_Chooser and Spec_Color_Intensity to black color.
SpecIMGColor_Intensity could stay as it is. We’ll also change the Cubemap_Color_Intensity to transparent color.
Now let’s talk about Diff_tint. Diff_tint as the name suggests basically tints your diffuse with a chosen color. If you wanna tint your diffuse you could choose the color you want from it. But since we’re already using a diffuse we could just make sure our diffuse has the color we need. So if you just wanna use the color your diffuse already have then set it to transparent. This how your values should look like:

![image 74](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/55bd2b21-ff62-4d9f-9ba5-7c19e06a0178)

An example of a how the mesh looks with opacity at 0.8:

![image 75](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/a9fde7cc-2a0f-4074-97fd-7c78853f13d1)

If you just wanna use the material for basic color opacity, then i would suggest importing a fully black image for spec and fully smooth normal for normal. The hash for normal color is 8980ff.

Material allows us to do some pretty cool things with gradients using this material. Tops are done with the alpha material, the skirts are done with the translucency material.

![image 76](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/62a5144b-d695-4ea9-972b-2ed76ca4f2e5)

Picture of how a static mesh works with this material (Thank you to Padme4000 for giving me permission to post this, mesh belongs to [Padme's Cabin Additions and Memorials (LE3)](https://www.nexusmods.com/masseffectlegendaryedition/mods/631) which i highly recommend)

![image 91](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/5eb834f6-466a-4c95-957c-c4749c30bf9c)

Now let’s see how we can make colored translucent material work for le2. 

# Diffuse/Colored Translucent Look Material for LE2

LE2 version of the material is a bit different because it doesn’t work with the diffuse opacity, it only has a normal texture and VSR color values.


## Creating the pcc and cloning stuff for Translucency (LE2)

Now let’s start with creating a new pcc like always. Make sure you choose LE2 when it asks and let’s call it **BIOG_TRANSLUCENT_**. Now we’re gonna open asset database and make sure we’re in the LE2 database section. Then we’ll switch to the **Meshes **and search for “**ASA_HGR**”. Then we’re gonna select this:

![image 77](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/05f8a9f2-cd82-417a-b794-a1571227e4a9)

And right click to this pcc and choose open usage:

![image 78](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/358856bb-7c78-47b0-b406-cb05044f7529)

This is the material we need to drag and clone all references to our new pcc:

![image 79](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/c83fb41b-5618-4963-87b1-a8dd8b66f8c9)

Let’s right click and clone this so that we can create our own new folder:

![image 80](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/0d01ca4d-23c3-45ce-b2b9-8db14e14076b)

Once that is done let’s make its index 0 and rename it to **TRANSLUCENCY_**. Don't forget to untick the forcedexport on the ExportFlags like this:

![image 93](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/afe5ae7c-3949-4d82-878c-16fa50001a54)

Now we’re gonna carry our material and the norm file in to the new folder. Let’s choose our material that is at the root right now and link it to our new folder. Then we’ll need to rename our material. So let’s go to the metadata section and rename our material to **TRANSCLUCENY__MAT_1a **and save it. The norm file we need to move is under here:

![image 81](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/07a75481-c4af-47c7-9ae2-7d98a2bb2184)

So let’s carry that under the new folder like the material and rename it to **TRANSLUCENCY__Norm** and save it.

## Preparing the Scalarparametervalues for pcc (Translucency LE2)

Now that, those are set we can start looking to the **material properties**.

![image 82](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/ba1a38d1-d871-44e7-a531-072b1e4f6bee)

**Textureparameter** is already set, the reason why we didn’t clone another norm file like before is because the format of this norm file is bc5 which is a high quality one. 

So we can start checking the **scalarparameter** values. Let’s start from the bottom. 
**Fresnel Control Scalar** is something that gives a white effect on the mesh corners and such. The difference in pics:

![image 83](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/2d81dfba-15de-4eb3-90fb-a1a4d3e44894)

So i would suggest setting it to zero unless you want that kind of effect for your mesh. **Cubemap** intensity also makes things unnecessarily shiny, so I would suggest setting that to zero too. 

**VSR_Opacity** is one of the main parameters we need to use in this material. Like in the le3 version it changes the opacity of the mesh. The lower the value is, the more see through your mesh will be. So just try different values and see which one matches your wishes for the mesh best.
**Distortion** is also likely give an unnecessary effect on the mesh so let’s set that to 0 as well. 

## Preparing the Vectorparametervalues for pcc (Translucency LE2)

Now let’s move to the vector parameter values:

![image 84](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/32d601dc-ea18-4374-92fc-4d2c0c40ccfa)

As you can see there are two different values. Make sure your settings for color wheel is enabled:

![image 85](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/b08fc28d-fd2f-4143-bc9b-2f20caf14fd9)

If we were to give these colors to vsr_colour items:

![image 86](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/263a9889-0ef3-4c73-8f72-556cd38e3296)

The outfit looks like this:

![image 87](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/9f7d2720-7fc8-4cf9-a3c4-4b7504d57416)

This shows that item1  **VSR_Colour_01** which is the bottom one in the vector parameters sections is the primary color giver of the material, while the top one changes the color of the outline of the mesh. If you give the same color to both then you can have a fully smooth colored mesh with opacity, but it’s up to you to choose the colors as the way you want it.  

Another thing you need to know that, the colors we choose for the visors items don’t look as exactly the same in the game. They sort of turn into more diluted versions of them. So make sure to make them a bit more darker to get the right results in the game. You can tinker with different values to understand the process a bit better.

Now let’s go back to the Norm file this material uses. Originally this is the norm file the material uses:

![image 88](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/975cf10f-f974-4314-b751-247b74932234)

Which could be useful for a visor but obviously it’s not useful for us. If you wanna use this material for just color translucency then what you need is a fully smooth normal texture. So basically open your preferred paint program like photoshop etc and make a 1024x1024 new black file. Then on the color wheel make your color to hash **8980ff** value. Then choose a paint bucket and drop the color on the texture. Then just save it as a smooth normal texture which can be used for future stuff. 
But if you wanna use it to give diffuse patterns for it, that’s also possible. What you need is to create a very detailed normal version of your diffuse, like if you’re using the photoshop filter->3d->Generate Normal map to create your normals, then choose the detail value like 100. Here is how it looks with a **Dodgerblue** standard color selected for both visor color values, and with a detailed normal:

![image 89](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/d48701a5-8925-4a3f-8b0e-b31a50ff1076)

If your normal doesn't look well, you could try upscaling your texture before creating your normal. You could also try different normal values to get the best look you want.

There is also another way to do this, which is to import blue tinted version of your diffuse. Which might be a better way to get the pattern of your diffuse to the mesh.
This is how it looks with the blue tinted diffuse imported on the normal file for example:

![image 90](https://github.com/ME3Tweaks/LegendaryExplorer/assets/124838767/263f77e2-aa9e-430a-8a39-1113238970ea)

It doesn't change the mesh but gives the pattern to it which might be what you want. I would suggest tinkering with different patterns and such to get the hang of the material.


This concludes all the materials i wanted to talk about. In the end we have 4 pccs with newly made folders inside to clone to our own pccs. I hope this guide was useful. Have fun trying it all out!