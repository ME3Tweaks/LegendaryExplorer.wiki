# Introduction

So you will some repeated information from my other tutorials but a little bit more information too. So you don't have to sieve through the other tutorials. The tutorials I will be repeating information from are;

How to get your meshes setup for import into a PCC found [here](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/How-to-get-your-meshes-setup-for-import-into-a-PCC#setting-up-the-mesh-uvsmaterials-in-blender)
Adding your outfit armour for Shepard as a new asset found [here](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Adding-your-outfit-armour-for-Shepard-as-a-new-asset)

So this tutorial will assume you already know how to set up your DLC and have a general idea of where everything is in Lexplorer

What we'll be using;
 - Blender
 - Legendary Explorer
   - Mesh explorer
   - Package Editor
 - Trilogy Save Editor

# Blender

In blender you want to setup your mesh for multiple materials before trying to import into a PCC
 - Each mesh part that requires a material must have the material assigned in blender
 - The order of the materials only matter once you reach importing into a PCC so they can be any order in blender
   - however if you want to use the FemaleMaterialOverride or MaleMaterialOverride for a casual outfit in the Coalesced make sure your first texture in the order is the one you want to be able to override as it will only ever override one material that being the first (thanks to munchyfly for working this out)
 - This is for any meshes including outfits, hairs and objects.

1. So once your mesh is ready (and still in separate pieces) for materials it is a good time to assign each part to their material while they are separate (see Figure 01)
 - So if you have 3 parts before joining and want 3 materials make sure to assign the parts to their material which would mean you have 3 materials

![Figure 01](https://i.imgur.com/LlLB885.png)

_Figure 01_ [Link](https://camo.githubusercontent.com/8bb633315c9c9dae7dfbbbac792a221aa39c9e33ed76013fb733d5fd84a8444c/68747470733a2f2f692e696d6775722e636f6d2f4c6c4c423838352e706e67)

2. Before joining mesh parts make sure their UV's are all named UV0 or at least the same name as each other (see Figure 02)

![](https://i.imgur.com/6N2rMj9.png)

_Figure 02_

3. So when you join you will have 1 mesh but still have 3 materials (see Figure 03)

![](https://i.imgur.com/vfriPpL.png)

_Figure 03_

This blender addon though paid ($5) is one I highly suggest if you have a mesh with many UVs, as it makes merging them much easier. [UV-Outfit - Merge](https://blendermarket.com/products/uv-merge)

# Package Editor

1. This happens when the mesh you imported over doesn't have enough Materials applied as you need (see Figure 4)

![](https://i.imgur.com/lgYEqGb.png)

_[Figure 4](https://i.imgur.com/lgYEqGb.png)_

2. To fix this lets click on the Material (1) then click on Add Array Element (2) (see Figure 5)

![](https://i.imgur.com/UL76N3M.png)

_[Figure 5](https://i.imgur.com/UL76N3M.png)_

3. Now a button will appear called Set click that to apply the additional Material slots (see Figure 6)

![](https://i.imgur.com/nxf4tZ8.png)

_[Figure 6](https://i.imgur.com/nxf4tZ8.png)_

4. Now to assign our Materials we need to look at our new PCC in Package Editor at the same time as Meshplorer (see Figure 7)
    - this is where our order of materials from Blender come into play, the order of your materials must match the same order as blender
    - Look at the number next to our other materials. In the example it is 856
    - Click on one of the blank (null) material slots in Meshplorer
    - Type in the number from the material in the PCC so 856
    - Click Set
    - Repeat for other needed materials

![](https://i.imgur.com/bJ8PkFF.png)

_[Figure 7](https://i.imgur.com/bJ8PkFF.png)_

5. Now as you can see all the mesh parts are now showing. Press CTRL + Shift + S to save what you've done (see Figure 8)

![](https://i.imgur.com/VHz3ujv.png)

_[Figure 8](https://i.imgur.com/VHz3ujv.png)_

# Hair

So assuming you have followed the above and assigned all your materials in both blender and your package (PCC) the next step is using save editor to make it show in game.

1. So like normal you will point to your mesh name in save editor (see Figure 9)
 - for my example I use biog_hmf_hir_padme.Hair_Pad01.HMF_HIR_Pad01_MDL
 - biog_hmf_hir_padme is the name of the package (pcc)
 - Hair_Pad01 is the folder within the pcc that your mesh is in
 - HMF_HIR_Pad01_MDL the name of your mesh

![](https://i.imgur.com/y2Bwjkd.png)

_[Figure 9](https://i.imgur.com/y2Bwjkd.png)_

2. Now in order for multiple materials for hair to work we have to remove the references to textures within save editor (see Figure 10)
 - under texture parameters remove all texture references so they become 'empty'
 - this way the game reads the DLC for the information instead of the save file

![](https://i.imgur.com/X8wElLA.png)

_[Figure 10](https://i.imgur.com/X8wElLA.png)_

Now when you or your mod user loads their save, the game should show your hair with all its materials