# Introduction

Originally we would use the `.mem` format. However some may not know this but there is a new format for texture modding, and while the mem format still exists the new format has the benefit of not needing to vanilla your game every time you want to install another DLC mod with ME3Tweaks Mod Manager. That format is called [texture override or alternatively m3to](https://github.com/ME3Tweaks/ME3TweaksModManager/blob/staticfiles/documentation/texture_overrides.md). The link takes you to the texture override documentation.

So this guide will:
- explain how to convert your MEM mods to the m3to format. 
  - Those steps also can work for users wanting to convert a mod for personal use. Though do NOT release anything you make if you do NOT have permission for it.
- go over steps on creating texture mods with the new format without an MEM base.

If you have a mod in the MEM format, it is much better to use the auto converter method than the manual method. This is due to a huge quality loss for dxt1/5 when using the manual texture override method to create the files. 

It is also completely valid to first create your mods as MEMs if that is your preferred method, even without taking the above into account. I just suggest releasing as a texture override rather than an MEM.

## What you need

- ME3Tweaks Mod Manager
- a DLC mod for the game you're making the M3TO textures for
  - you can learn how to set one up [here](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/How-to-create-your-DLC-mod-base)
- The MEM mods you wish to convert if you are converting
- Textures ready if you are creating a m3to from scratch

# Converting an MEM to M3TO

To use the converter you need to activate developer mode in ME3Tweaks Mod Manager by going to `Actions > Settings > Clicking Developer Mode.`

<img width="350" alt="2026-11-10_16h22_26" src="https://github.com/user-attachments/assets/be623cc9-1a47-4ceb-92ac-776d9390038b" />

<img width="600" alt="2026-11-10_16h21_16" src="https://github.com/user-attachments/assets/fbff424c-c157-4339-b972-33bdb09e4990" />

Now you want to import the MEM mods you want to convert into the ME3Tweaks Mod Manager. Drag and drop the mem mod over the manager and when it gets a pop up click Import.

<img width="386" alt="2026-11-16_17h15_23" src="https://github.com/user-attachments/assets/e67db552-c677-431a-961b-bc38d4e3c6d2" />

To use the converter go to Beta > Convert .mem to M3 Texture Override

<img width="424" alt="2026-11-16_17h12_56" src="https://github.com/user-attachments/assets/b5979eb7-c702-4fc6-be21-94c9cce471e2" />

Now pick the mem mod you want to convert, in my example I am converting my LE2 Black Jeans Dress. Then click Convert.

<img width="450" alt="2026-11-16_17h24_47" src="https://github.com/user-attachments/assets/7b44b6aa-3747-4eba-aa42-9f53ef672601" />

Now select your DLC mod. If only converting one mod it will be the one DLC mod you created. If you plan to convert multiple for the first one you can target the DLC mod you plan to install. After target the alt DLC mod. Then press Select.

<img width="450" alt="2026-11-16_17h27_31" src="https://github.com/user-attachments/assets/c340e622-f9db-4202-b1ab-9b1f4d83d4e3" />

This then pops up.

<img width="450" alt="2026-11-16_17h29_09" src="https://github.com/user-attachments/assets/813f4d81-b537-446b-bdd3-aca6daffc6c4" />

So if your mod does target a DLC mod, you want to do what this popup suggests. If not you can press Restore.

If you have the texture already installed you can press Skip Install otherwise click Install Textures.

<img width="450" alt="2026-11-16_17h30_43" src="https://github.com/user-attachments/assets/967a4f09-1207-4603-828f-8496d7f8fc34" />

Then wait for the conversion to finish.

If you are making more than one conversion copy the created files into your other DLC mod.

# Creating a M3TO from Scratch

For this we want to make our package where your textures will be stored. In Me3TweaksModManager go to `Tools > Legendary Explorer (Stable)`

<img width="450" alt="2026-11-18_16h26_38" src="https://github.com/user-attachments/assets/6818c273-8d61-4904-b4d6-19a2f37f9cf6" />

Next you want to go to the `Core Editors` tab in Legendary explorer once it loads and then `Package Editor`.

<img width="450" alt="2026-11-18_16h29_37" src="https://github.com/user-attachments/assets/1cec2703-7681-470c-aaf6-373e9130e9fa" />

Once that opens go to `File > Create new > New empty package` or alternatively press `Ctrl + N`

<img width="450" alt="2026-11-18_16h39_25" src="https://github.com/user-attachments/assets/ff21c0a0-58c7-4e3a-82a0-84276d31a85e" />

Choose the game you're making the texture override for, in this example Legendary edition 2.

<img width="450" alt="2026-11-18_16h40_41" src="https://github.com/user-attachments/assets/ff5a677b-383b-4823-9f56-65d85db56565" />

Direct the explorer to your DLC mods CookedPCConsole folder, name your new package `TO_DLC_MOD_MODNAME` for example mine is `TO_DLC_MOD_Jeans_Dresses.`

Now you will have a blank package file.

So in order to override a texture in the game we need to recreate the path to the texture like it is in vanilla packages. We can find this out via a package that holds the texture. This guide assumes you've already got your textures ready so know what the vanilla name is.

If you haven't yet extracted a texture, you can check [out this guide](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Extracting-Meshes-Textures). If you want to refresh your memory on how to setup Asset Database or how to use it, please check out that guide as well.

Now like in that guide we do need to use Asset Database to find a package that has the texture we want to override, so we can copy the path it uses.

Go back to Legendary Explorer (don't close your package), and go to `Utilities tab > Asset Database`

<img width="450" alt="2026-11-18_17h22_28" src="https://github.com/user-attachments/assets/6b4939bf-5018-4076-a944-6af63c69d114" />

Switch to the textures tab and type in the search bar the name of the texture. For example for me it is `HMF_ARM_CTHk_` I will be replacing the Diffuse, Norm and Specular but I don't need those names to search for the texture. Just the first part.

Select the texture in the left panel
- Optionally click Toggle Texture Rendering if you want to double check it is correct texture

<img width="600" alt="2026-11-18_17h30_26" src="https://github.com/user-attachments/assets/66d16a63-9910-4721-9d43-5cb941f5733f" />

Now right click one of the packages in the right panel and open usage.

<img width="319" alt="2026-11-18_17h32_17" src="https://github.com/user-attachments/assets/6c0795b2-2456-4d69-9c2e-08d9bcad479e" />

By choosing open usage it should auto go to the correct texture in the folder(s) it is nested in. As seen in the below image. So you want both your package and the one we just opened side by side. Drag the very first folder in this case CTHk over to the uppermost thing in your new package `TO_DLC_MOD_MODNAME` and with the pop up select Add only

<img width="1200" alt="2026-11-18_17h33_18" src="https://github.com/user-attachments/assets/2604b11b-e1ba-4493-a568-31917bdb0a93" />

Now in this case we only have `CTHk` however when looking at the textures `Metadata` tab we can see the `In-Memory Path` says `BIOG_HMF_ARM_CTH_R.CTHk.HMF_ARM_CTHk_Diff`

<img width="565" alt="image" src="https://github.com/user-attachments/assets/353c6f85-f1a4-4040-b588-ff3060895515" />

So what we first want to do is rename the folder we just copied over to `BIOG_HMF_ARM_CTH_R` in the same Metadata tab, when you have the new name in hit enter key then this should pop up:

<img width="425" alt="2026-11-30_22h37_52" src="https://github.com/user-attachments/assets/b2756a31-3210-4956-8f63-3f9c2b5f1929" />

Press OK.

<img width="348" alt="2026-11-30_22h38_36" src="https://github.com/user-attachments/assets/43cc0452-8cbd-4846-8505-206d09fac57c" />

Then make sure to click save before moving away from the Metadata tab.

Repeat for other nested folder(s) if there is more than one to get to the texture you are editing. Once you have all your folders you copy over the textures you are editing. If you are only editing the Diff then you only copy that over.

Please ignore that the `BIOG_HMF_ARM_CTH_R` isn't yet here, I was going to make it a final step, but realised that was just complicating things.

<img width="1200" alt="2026-11-18_17h35_47" src="https://github.com/user-attachments/assets/4714eacf-9c7a-47a1-af5e-c5963dc55103" />

Once finished, select the texture you want to override in your package. Then go to the texture tab and click `Import from File`

<img width="1354" alt="2026-11-18_18h57_51" src="https://github.com/user-attachments/assets/52e21fad-25cb-4fec-a087-bad0409c1d0c" />

Press OK in the next pop up if a new dlc mod, if you already have textures in your mod it should technically auto select the correct tfc but if not find it in the drop down.

<img width="601" alt="2026-11-18_18h58_04" src="https://github.com/user-attachments/assets/fa6cea5f-b72d-4c43-8aaa-a76ef7469b4f" />

Now navigate to your new texture and click open. If you have no texture mods yet in your mod it should come up with the below pop up auto filled with the name of your DLC mod. Press OK

<img width="650" alt="2026-11-18_19h04_36" src="https://github.com/user-attachments/assets/83efaa6c-5137-4fac-b0c7-49afd46534b3" />

You might get a popup like this, it is ok to close this. It is just telling you what it did if the format doesn't support something. Your texture should still be ok though.

<img width="450" alt="2026-11-18_19h06_25" src="https://github.com/user-attachments/assets/6bb02c0b-b587-485f-a1c2-0c14572cb7df" />

Repeat if you have more than one texture to replace until you have replaced them all.

Now you want to make sure each texture is setup as a ForcedExport. Go to the metadata tab

<img width="1346" alt="2026-11-18_20h08_46" src="https://github.com/user-attachments/assets/c5332cda-7288-43cf-970d-31f25db7e2b6" />

Click on the area for `0x28 ExportFlags` and click on the box next to `ForcedExport`

<img width="452" height="150" alt="2026-11-18_20h09_46" src="https://github.com/user-attachments/assets/b77b06f2-efd8-4624-bcde-2c933252a1f6" />

Then click on `Save all changes`

<img width="480" height="168" alt="2026-11-18_20h09_56" src="https://github.com/user-attachments/assets/1f34d6d0-3ea7-443e-a36f-566241d3d784" />

Repeat for each texture in your package.

<img width="600" alt="2026-11-30_22h52_56" src="https://github.com/user-attachments/assets/a9bbb43e-a297-494a-9523-fc3630b9a039" />

When you're done the next step is setting up your m3to json.

## Setting up the m3to json for Manual

Create a new text file, and rename it `TextureOverride-NAME.m3to` for example mine is `TextureOverride-DLC_MOD_Jeans_Dresses.m3to` though it doesn't have to be named after the DLC_MOD. It can be whatever you want, I just name it after that as it is just easier to do.

Open it in the program you want to use. 

If you have just one texture that you are overriding then you want something like this:

```jsonc
{
    "game":"LE2", // Game your texture is for
    "textures":[
        {
        "sourcepackage":"TO_DLC_MOD_Jeans_Dresses.pcc", // name of your new package
        "textureifp":"BIOG_HMF_ARM_CTH_R.CTHk.HMF_ARM_CTHk_Diff" // the path to your texture and the texture name. 
        }
    ]
}
```
Example when editing the Diff, Norm and Spec:

```jsonc
{
    "game":"LE2",
    "textures":[
        {
        "sourcepackage":"TO_DLC_MOD_Jeans_Dresses.pcc",
        "textureifp":"BIOG_HMF_ARM_CTH_R.CTHk.HMF_ARM_CTHk_Diff"
        },
        {
        "sourcepackage":"TO_DLC_MOD_Jeans_Dresses.pcc",
        "textureifp":"BIOG_HMF_ARM_CTH_R.CTHk.HMF_ARM_CTHk_Norm"
        },
        {
        "sourcepackage":"TO_DLC_MOD_Jeans_Dresses.pcc",
        "textureifp":"BIOG_HMF_ARM_CTH_R.CTHk.HMF_ARM_CTHk_Spec"
        }
    ]
}
```

So for every texture you are editing in the pcc, you want to add to this m3to file. Add a , after the last } and then add a new block of

```json

        {
        "sourcepackage":"TO_DLC_MOD_MODNAME.pcc",
        "textureifp":"Package.Package.TextureName"
        }
```

# Setting up your moddesc.ini for the Texture Override asi

This is a quick edit so you can do so via opening your moddesc.ini in your editor of choice. You can find it next to your DLC_MOD_YOURMODNAME folder.

And add below the [CUSTOMDLC] section:
```json
[ASIMODS]
asimodstoinstall = ((GroupID=89))
```
<img width="364" alt="2026-11-30_23h11_33" src="https://github.com/user-attachments/assets/9caf4ab6-3543-4ce7-a34b-6055f3987286" />

# Setting it up for more than one texture option

Currently if you want to auto convert multiple mems to m3to you want two dlc mods setup. One that will be the mod you're using to install to the game and/or release. The second for using the converter, as currently it overrides any m3to's in the dlc folder.

If you're creating the files manually, you do not need two dlc mods to set this up.

## Setting up your DLC mod for the options.

In your installation/release DLC mod create a folder to house your options. You can in fact call it options. This folder will sit next to your DLC_MOD_YOURMODNAME folder.

<img width="291" alt="2026-11-30_23h09_14" src="https://github.com/user-attachments/assets/f2df4e56-e7d1-406f-be1b-9a2a35ee6f6f" />

In this folder make folders for each option you are making. If your mod will have several different options for different retextures you can make nested folders. Such as:

- `Options\KasumiDress\Jeans\Black`
- `Options\N7Dress\Jeans\Black`

Such as for my mod:

<img width="314" alt="2026-11-30_23h09_20" src="https://github.com/user-attachments/assets/96cbc488-33c2-4eb5-8677-53a764d3aa63" />

This next bit assumes you already have your manual or auto converted MEM to m3to setup and ready to go.

Copy your `TextureOverride-DLC_MOD_YOURMODNAME.m3to` and `TO_DLC_MOD_YOURMODNAME.pcc` into the option folder it applies to.

In my case I copy them into the folder called Black as it is my Black jeans dress retexture.

## Using the Converter

You want to repeat the converter steps, but make sure to target the DLC mod you are not planning on installing. Then repeat the steps of copying into the option folders you make.

## Manually Creating the Options

If you are creating options for the same texture, like for instance my mod is different retextures of the N7 dress. So different colour options of a Jeans variant of the dress I did.

All you need to do is open the `pcc` in the `CookedPCConsole` folder again and import the texture that is **different **. You do **not** need to reimport the textures that don't change across versions.

Repeat the steps of copying into the options folders you created.

### Setting up the moddesc for your options

Now this is where we don't manually edit the moddesc.ini and instead use the editor for it in `ME3TweaksModManager.`

Right click our mod and go to `Moddesc.ini Editor`

<img width="450" alt="2026-11-30_23h28_11" src="https://github.com/user-attachments/assets/ce51df82-dacb-427f-8249-ed6bae9bc46a" />

This is then what will pop up, with some of the information you filled in when setting up your DLC mod.

<img width="1000" alt="2026-11-30_23h28_56" src="https://github.com/user-attachments/assets/b8cc8b1d-662f-4e41-9727-dd0990e943bd" />

We want the `Alternate DLC (Custom DLC) tab. Click the `Add new Alternate DLC` button.

<img width="800" alt="2026-11-30_23h29_40" src="https://github.com/user-attachments/assets/dd75ecd1-c971-4645-9dd4-7c769987d849" />

Click the name to expand

<img width="657" alt="2026-12-01_10h58_40" src="https://github.com/user-attachments/assets/7e6d985d-2e14-45ce-8906-87951b5d7c9a" />

Now you want to start filling in information.

Change ModOperation from `OP_Nothing` to `OP_ADD_FOLDERFILES_TO_CUSTOMDLC`

<img width="450" alt="2026-12-01_11h00_12" src="https://github.com/user-attachments/assets/5582bd67-a241-4f60-b584-8b51d2091c28" />

- Condition - COND_MANUAL
  - this means that the user has to pick the option they want to use
- ModAltDLC
  - this will be the path to your option folder in the example below it is `Options\Black`
- ModDestDLC
  - this is your mods CookedPCConsole folder. So `DLC_MOD_YOURMODNAME\CookedPCConsole` in the example below it is `DLC_MOD_Jeans_Dresses\CookedPCConsole`
- FriendlyName
  - this is the name users see. So for mine I named it `Jeans Dresses - Black` to define what the texture is but also what colour since my mod includes different colour options.
- Description
  -  the description of the option. You can use it to explain what the option is in further detail.
- CheckedByDefault
  - so when making options you want this set to `true` for the option you want to be the default install option. Only one in each group can be set to `true`.
- OptionGroup
  - this is what defines what is in each group. For every option in the same group they need to have the same `OptionGroup` name. 
  - So if you are making several retexture options for one mesh it is best to make them into `OptionGroup`s one for each group. For example all my jeans dresses because they retexture the same mesh all use the `Jeans Dresses` `OptionGroup`

<img width="533" height="542" alt="2026-12-01_11h02_50" src="https://github.com/user-attachments/assets/6fcc2f27-0027-4a05-8ca3-1c785b05d0cb" />

Repeat for every option, though if you're making something where you have multiple options for retexturing same mesh such as me with the jeans dresses instead of clicking the `Add new Alternate DLC` button again you can click the clone button.

<img width="498" alt="2026-12-01_11h12_21" src="https://github.com/user-attachments/assets/1714e6d8-637d-4b7e-8d55-cd96563217fc" />

<img width="443" alt="2026-12-01_11h13_03" src="https://github.com/user-attachments/assets/31d977b5-f1be-44d0-95a8-41f4e69b92ce" />

Then update the information, as you can see it says 2 but once you update the name it will update that.

<img width="564" alt="2026-12-01_11h15_00" src="https://github.com/user-attachments/assets/f78f908f-96b0-4a89-a105-c91101f95738" />

Repeat until you have all your options. Making sure to turn off `CheckedByDefault` from true to blank or false on all but one option in each `OptionGroup`
