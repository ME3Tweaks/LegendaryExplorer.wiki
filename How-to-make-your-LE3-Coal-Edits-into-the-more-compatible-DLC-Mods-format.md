Whether you're updating your coalesced edits into the DLC mod format or someone just wanting to make their own DLC coal edits. I hope this tutorial will help you. This page is for LE3 though will work for ME3 OT too.

# First we have to make our DLC mod using [ME3 Tweaks Mod Manager](https://www.nexusmods.com/masseffectlegendaryedition/mods/2)

1. Go to tools > Generate new DLC Mod Starter Kit > Pick the game you're making it for. (See Figure 01)

![](https://i.imgur.com/OZd7oox.png)

_Figure 01_

2. Fill in the DLC mod form (See Figure 02) further explanations can be found by hovering over the red exclamation points
   - Right side shows used Mount Numbers from the games as well as Mount Numbers used by mods. 
   - Remember Mount number, TKL number have to be a unique number

![](https://i.imgur.com/1raWWJG.png)

_Figure 02_

3. Now to quickly go to your DLC mod folder Right click on your mod in the left panel and click open Mod Folder (see Figure 03)
![](https://i.imgur.com/N6utNEk.png)

_Figure 03_

# *LE3 DLC Coal Mods*

1. First you want to unpack the games vanilla Coalesced.bin so you have a base to go off of. 
   - For me it is in C:\Program Files (x86)\Origin Games\Mass Effect Legendary Edition\Game\ME3\BioGame\CookedPCConsole
2. Copy it into a folder preferably not your DLC folder
   - For example I put it in D:\MELE\LE3 Coalesced Edits LE3
3. Rename the Coalesced.bin just so you know which one it is. So I renamed mine LE3Coalesced.bin (see Figure 04)

![](https://i.imgur.com/Hpo6mwm.png)

_Figure 04_

4. Now drag and drop the Vanilla LE3Coalesced.bin over the ME3 Tweaks Window (see Figure 05)

![](https://i.imgur.com/ZveDaEq.png)

_Figure 05_

5. you should now have a unpacked folder named LE3Coalesced if you named it like mine (see Figure 06)

![](https://i.imgur.com/uVxzbhl.png)

_Figure 06_

6. The folder should have BioGame.xml etc (see Figure 07)

![](https://i.imgur.com/KTpNmqp.png)

_Figure 07_

7. Now in your Default_DLC_MOD_YOURMODNAMEHERE folder CookedPCConsole copy your Default_DLC_MOD_YOURMODNAMEHERE.bin this is your DLC's coalesced file 
   - mine is in D:\MELE\ME3TweaksModManager\mods\LE3\LE3 Increased Distance for Photo Mode\DLC_MOD_LE3PhotoEdits\CookedPCConsole

![](https://i.imgur.com/ORVgjyy.png)

_Figure 08_

8. Now drag and drop your Default_DLC_MOD_YOURMODNAMEHERE.bin over the ME3 Tweaks Window like we did for the vanilla LE3Coalesced.bin (see Figure 09)

![](https://i.imgur.com/x7g3U8g.png)

_Figure 09_

9. Your unpacked Default_DLC_MOD_YOURMODNAMEHERE.bin should look like this (see Figure 10)

![](https://i.imgur.com/QDR2eJS.png)

_Figure 10_

10. Now we can pick what we want to edit, look through the files till you find what you want to find. For the sake of this tutorial I will be showing photomodetetherdistance like I did in my [Increased Distance for Photo Mode](https://www.nexusmods.com/masseffectlegendaryedition/mods/332) so lets open the BioGame.xml
 - When editing vanilla or edited Coal files or anything that has long lines in Notepad++ I find it useful to turn on Word Wrap.
 - Go to View then click on Word Wrap (see Figure 11)

![](https://i.imgur.com/UgI1VUD.png)

_Figure 11_

11. This is what it looks like when we first open our Vanilla unedited LE3 BioGame.xml (see Figure 12)

![](https://i.imgur.com/ggjec61.png)

_Figure 12_

12. Now let's open the vanilla uniedted LE3Coalesced unpacked BioGame.xml and locate what you want to edit (see Figure 13)
    - So we'll find that the property photomodetetherdistance (2) falls under is the section sfxgame.bioplayercontroller (1)

![](https://i.imgur.com/FO8WQza.png)

_Figure 13_

13. So first we need to understand some stuff the type/value type:
 - type="2"
   - this is found in LE3/ME3 Coalesced files and is usually the default value. As you will see with the photomodetetherdistance type

 - types we will use in our edited LE3/ME3 Coalesced edits so to our Default_DLC_MOD_YOURMODNAMEHERE.bin 
   - 0 = this will override a non-array line what this means is that this will not work for outfits even if you are only editing the effects
   - 3 = Adds the line you have written
   - 4 = Removes the line you are referencing. Must be vanilla in order to be removed

14. So in our DLC BioGame.xml (see Figure 14)
 - We want to add the sfxgame.bioplayercontroller section under Sections
 - Property Name photomodetetherdistance
 - Copy the vanilla line Property name="photomodetetherdistance" type="2">1000.0</Property 
 - Make the edit you want to make and change type to 0 so it will override the original line
 - so for me it becomes Property name="photomodetetherdistance" type="0">100000.0</Property
 - We change it to 0 as we are changing a vanilla line, not adding or removing
 - Add /Section
 - Add /Sections

![](https://i.imgur.com/q50BcYN.png)

_Figure 14_

15. Now if we have finished our edits save the edited BioGame.xml from our unpacked Default_DLC_MOD_YOURMODNAMEHERE.bin folder
16. Drag and drop the Default_DLC_MOD_YOURMODNAME.xml over ME3Tweaks Mod Manager (see Figure 15)

![](https://i.imgur.com/9zQWBDj.png)

_Figure 15_

17. You should now have Default_DLC_MOD_YOURMODNAME.bin in your unpacked DLC coalesced folder (see Figure 16)

![](https://i.imgur.com/MOEJG0O.png)

_Figure 16_

18. Copy and paste your new Default_DLC_MOD_YOURMODNAME.bin into your DLC folder (see Figure 17)

![](https://i.imgur.com/y5bmzue.png)

_Figure 17_

19. Now we are ready to test our mod in game before we think of releasing it (see Figure 18)
    - Refresh the list in ME3 Tweaks Mod Manager
    - Highlight your mod in the left panel
    - Click on Apply Mod
    - Click on start game and test your changes

![](https://i.imgur.com/Y0Et2F0.png)

_Figure 18_

20. If all is working, you are now ready to deploy your mod into a .7z so you can release it (see Figure 19)
    - Right click your mod in the left panel
    - Click Deploy mod to 7z file for distribution

![](https://i.imgur.com/rudu9dM.png)

_Figure 19_

21. If everything is ticked on the window that pops up you are good to go and hit Deploy to .7z (see figure 20)

![](https://i.imgur.com/RxsReFy.png)

_Figure 20_

22. Save the zip to your desired location and click save (see Figure 21)

![](https://i.imgur.com/WLpOOdL.png)

_Figure 21_

23. Click yes on this pop window to take you to the pop up window that will let you upload the Mount Number, Mod name etc to the database (see Figure 22 + 23)

![](https://i.imgur.com/5rFisIR.png)

_Figure 22_

![](https://i.imgur.com/8GTlNXv.png)

_Figure 23_

24. Congratulations your mod is now ready to be uploaded to Nexusmods. Can't wait to see what you make

**Other things you may come across in Coelesced files**

True
 - whether an action is active

False
 - whether an action is inactive

# **If you are adding Armours/Casuals these values will come in handy:**

bHideHead=True or bHideHead=False
 - If false the head is not hidden, if true the head is hidden.

bHideHair=True or bHideHair=False
 - If false the hair is not hidden, if true the hair is hidden.

bHasBreather=True or bHasBreather=False
 - If false the breather or better known as the radio is not on. If true the breather/radio is on.

PlotFlag=-1 
 - when the PlotFlag is -1 it dictates to the game that the item/outfit should be in the locker as soon as you can access the locker
   - If making a mesh for both femshep and Mshep you want to keep the Plot flag as -1
   - If making a mesh just for Mshep you want to change the Plotflag from -1 to 26000 
   - If making a mesh just for femshep you want to change the Plotflag from -1 to 17662

# Little Bit extra information for adding/editing armour/casuals

So I decided to add a little example of what adding an outfit to LE3 Fullarmour would look like if you wanted to have no radio on, so it won't hide the head or hair as well. And then explain some of the extra information needed. Hopefully this will come in handy in the future for adding outfits rather than replacing them.

![](https://i.imgur.com/L8RdorU.png)

So the (Mesh=(Male="BIOG_HMM_ARM_CTH_R.CTHa.HMM_ARM_CTHa_MDL",Female="biog_hmf_arm_cth_r.CTHa.HMF_ARM_CTHa_MDL")
 - defines what mesh this slot uses. So for this it is the Alliance Uniform for both Male Shep and Female Shep
 - BIOG_HMM_ARM_CTH_R is the location
 - .CTHa. is the subfolder in the PCC
 - HMM_ARM_CTHa_MDL is the model/mesh

> GameEffects=("SFXGameContent.SFXGameEffect_PartBasedArmor_AmmoCapacityBonus","SFXGameContent.SFXGameEffect_PartBasedArmor_AmmoCapacityBonus","SFXGameContent.SFXGameEffect_PartBasedArmor_WeaponDamageBonus","SFXGameContent.SFXGameEffect_PartBasedArmor_ShieldBonus","SFXGameContent.SFXGameEffect_PartBasedArmor_HealthBonus")
 - This bit defines what bonuses the armour has, which I just copied from another full body armour

Id=140012,Name=711024,Description=711025,PlotFlag=-1,Type=CustomizableType_Torso
 - ID= must be a unique number so for example you wouldn't use 140012 for your mod because it is used in my mod which this example is from. But if you pick a random number it should be hard to end up with the same as someone else's
 - Name, Description I copied from another armour as well, as I noticed when null the game sometimes acted weird
 - PlotFlag=-1 so from out little key above we know this allows Casuals and Armours to auto be in the locker without having to buy them from anywhere for both Shepards.

Value type="3"
 - as from our key above we know this means this armour is a new addition to the armours available for Shepard

(bHasBreather=False,bHideHair=False,bHideHead=False),Id=140012,Type=CustomizableType_Helmet)
 - Again from our key above this data tells us that this particular armour doesn't have radio/breather, doesn't hide the head or hair and due to the ID being identical to the fullbodyappearances it means this data is applied to that full armour.

This is an example of a Casual outfit
> (Mesh=(Male="BIOG_HMM_ARM_CTH_R.CTHb.HMM_ARM_CTHb_MDL",MaleMaterialOverride="BIOG_HMM_ARM_CTH_R.CTHb.HMM_ARM_CTHb_MAT_1a",Female="biog_hmf_arm_cth_r.CTHb.HMF_ARM_CTHb_MDL",FemaleMaterialOverride="biog_hmf_arm_cth_r.CTHb.HMF_ARM_CTHb_MAT_1a"),Id=0,PlotFlag=-1,Type=CustomizableType_Torso)

As you can see in the mesh section we have something different, this is because for Casuals we can define what material it uses. Where in armours we can't. 

So this FemaleMaterialOverride="biog_hmf_arm_cth_r.CTHb.HMF_ARM_CTHb_MAT_1a" 
 - is telling the game to override the base material for that mesh with HMF_ARM_CTHb_MAT_1a