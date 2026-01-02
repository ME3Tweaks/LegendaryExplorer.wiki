# Introduction 

This is not a Step-by-Step beginner's tutorial, I will try to keep the language concise regarding the steps we'll follow in hopes that people will know what to search for if they find themselves confused by certain functionalities. This guide assumes you already have some familiarity with the tools, and have followed the steps outlined in the two articles below. It will **not** cover adding assets into the game itself:

[A guide for Multiple Material Meshes](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/A-guide-for-Multiple-Material-Meshes) and [Adding your outfit armour for Shepard as a new asset](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Adding-your-outfit-armour-for-Shepard-as-a-new-asset) by padme4000

I will be using **Blender 3.4**, but everything here should also apply to **4.0+**. Keyboard shortcuts will be written in brackets, for example: [Ctrl+A].

**Quick and Sloppy Glossary:**

<table>
  <thead>
    <tr>
      <th>Term</th>
      <th>Definition</th>
      <th>Notes / Examples</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Render</strong></td>
      <td>The process of generating a final image from a 3D scene.</td>
      <td>In Blender, you can render using <em>Eevee</em> (real-time) or <em>Cycles</em> (offline, physically accurate). In games, rendering happens in real-time during gameplay.</td>
    </tr>
    <tr>
      <td><strong>Texture Baking</strong></td>
      <td>The process of generating textures from complex meshes and materials.</td>
      <td>Baking allows games to display complex effects efficiently. Example: <em>AO baking</em> creates shadowed corners in a texture to save memory on engine calculating it dynamically.</td>
    </tr>
    <tr>
      <td><strong>Shader</strong></td>
      <td>Baseline program that controls and calculates how a surface reacts to light.</td>
      <td>Shaders define visual effects like reflection, transparency, glow, or surface detail. In Blender, shaders are built with nodes in the <em>Shader Editor</em>.</td>
    </tr>
    <tr>
      <td><strong>Material</strong></td>
      <td>The combination of textures, shaders, and settings that define a surface’s appearance.</td>
      <td>Materials tell a model if it looks like metal, skin, cloth, etc., including roughness, colour, and reflectivity.</td>
    </tr>
    <tr>
      <td><strong>Texture Mask</strong></td>
      <td>A black-and-white or grayscale image that controls where an effect or material applies.</td>
      <td>White = affected; Black = unaffected. Example: A mask could make paint appear only on certain armour parts or have the material pull skin colour.</td>
    </tr>
    <tr>
      <td><strong>Texture Map</strong></td>
      <td>A texture or image that stores data for a specific purpose in rendering.</td>
      <td>Examples: <em>Diffuse/Base Colour Map</em>, <em>Normal Map</em>, <em>Roughness Map</em>, <em>AO Map</em>. Maps define surface colour, lighting, shininess, and shadows.</td>
    </tr>
  </tbody>
</table>

# Mesh

## Step 1: Setting up the reference in Blender

<details>
<summary><em>(Skip this step if you already know how to set up game assets in Blender to preview animations.)</em></summary>

* Import a vanilla mesh into Blender. This will act as your reference later. Choose something simple rather than a full body armour so the T-pose is clearly visible. For this guide, I’m using _HMM_ARM_CTHb_MDL_ and _HMM_HED_PROSheppard_MDL_ for a human male port.

* In the **Outliner**, right-click → **New Collection**. Name it something like `reference`, `vanilla`, or anything you’ll remember later.

* Select everything [A] and drag everything into the collection.

* Delete the armature of the head mesh [Delete].

* Attach the head to the body skeleton by selecting the head mesh and, in the **Modifier Properties** tab, assigning the body armature.

<img width="200" height="450" alt="1" src="https://github.com/user-attachments/assets/94608429-be62-49bf-a431-3926bfaca64f" />

* With the mesh selected, right-click in the viewport and choose Shade Smooth. This will become relevant later.

* Select the head mesh and switch to **Weight Paint** mode. <br>
&nbsp;&nbsp;&nbsp;&nbsp; In **Object Data Properties**, delete every vertex group except: <br>
&nbsp;&nbsp;&nbsp;&nbsp; – Head <br>
&nbsp;&nbsp;&nbsp;&nbsp; – Neck <br>
&nbsp;&nbsp;&nbsp;&nbsp; – Neck1 <br>
&nbsp;&nbsp;&nbsp;&nbsp; – Chest2 (if applicable) 

* With **Head** vertex group selected, use the Gradient tool to paint the head fully red from the neck up.

| Before | After |
|--------|--------|
| ![](https://github.com/user-attachments/assets/31f7690b-ec0d-4b32-8f55-c9c823f44273) | ![](https://github.com/user-attachments/assets/48075c80-4506-46b2-8934-6bae0c414582) |

> I’ll go into the specifics of weighting later. For now, this step prevents facial deformation issues when importing animations for testing, since the game pulls facial animation data from FaceFX.

* At this point, the base reference setup is complete. Save a copy of this file, you can reuse it later when working on additional assets.

</details>

## Step 2: Setting up the new armour

* Import the mesh you want to port. The exact process depends on the file format; if Blender doesn’t support it natively, you’ll need a plugin. I'm using an outfit from ghostrunner for this tutorial.


<img width="%45" height="%45" alt="4" src="https://github.com/user-attachments/assets/7c3b34d4-b3cd-4edf-89fc-cce0ae467a42" />

* Before you change anything, go into **Edit Mode**, **Select** → **Select All by Trait** → **Non-Manifold [Shift+Ctrl+Alt+M]**

<table width="100%">
  <tr>
    <td width="40%" align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/f6a3d10d-2268-4c68-b469-fc669e9d372d" width="%90">
    </td>
    <td width="60%" valign="top">
      <strong>Edit Mode → Select → Select All by Trait → Non-Manifold</strong><br><br>
      This selects boundary edges, internal faces, and odd geometry.
    </td>
  </tr>
  <tr>
    <td width="40%" align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/cb262a46-9bfa-4d82-af6c-f3e9ff3a0c54" width="%90">
    </td>
    <td width="60%" valign="top">
      <strong>Mark the selected edges sharp [Ctrl+E]</strong><br><br>
      This marks the selected edges Sharp.
    </td>
  </tr>
</table>

* Still in Edit Mode, **Select All [A]** and **Merge [M]** → **By Distance**. On the bottom left corner set the **Merge Distance** to `0.0001 m`

* Repeat this for each separate mesh if applicable. You can select multiple objects and edit them together in **Edit Mode**. These steps prevent tearing later when modifying the mesh while preserving sharp-edge data.

## Step 3: Repositioning the asset

* Since the imported asset already has a functional skeleton, we’ll use it to position the mesh over the reference. Select the custom armour’s armature and switch to **Pose Mode**. 

* Enable **X-Axis Mirror** and pose the asset over the reference. Take your time here, most of the heavy lifting should happen in this step.

> If X-Axis Mirror doesn’t work, it’s usually due to bone naming mismatches. This feature relies on strict naming conventions (for example, `L_hand_finger_1` / `R_hand_finger_1` or `left_hand_finger_1` / `right_hand_finger_1`). You may need to rename bones manually; otherwise, you’ll have to eyeball it.

<table width="100%">
  <tr>
    <td width="55%" valign="top">
      <h3>Things to look out for while posing:</h3>
      <ul>
        <li>Use <strong>Local Orientation</strong> for more predictable transformations</li>
        <li>Work from parent to child (waist → shoulders → arms)</li>
        <li>Don’t hesitate to use <strong>Scale</strong> and <strong>Move</strong> if needed</li>
        <li>Mass Effect's T-Pose has shoulders rolled way back which might look unnatural on rest pose but needs to be replicated for it to look good in game</li>
        <li>Pay special attention that the joints are aligned at the right place; the mass of the limbs is secondary, the rotation comes first</li>
        <li>For precise editing, in <strong>Edit Mode</strong> → <strong>Bone Properties</strong> → <strong>Relations</strong>, toggle <strong>Connected</strong> and <strong>Inherit Rotation</strong> as needed</li>
      </ul>
    </td>
    <td width="45%" align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/9a38eb08-9ab2-4a1a-b54e-1ea5257891f3" width="%90">
    </td>
  </tr>
</table>

<img width="%45" height="%45" alt="8" src="https://github.com/user-attachments/assets/3f23fc1a-26fb-43e8-b87a-86e237f8cf9d" />

> If you see deformations like these, **do not move on to sculpting yet**. These are usually caused by stressed bones. If they can’t be reverted, you may need to fix them vertex-by-vertex in the next step.

* Once the mesh is aligned as closely as possible, select all loose parts in **Object Mode** → **Object** → **Join**. You should now have a single mesh. 

* Switch to **Sculpt Mode** to fine-tune areas that posing didn’t fully cover. This step may not be necessary.

* Use **Elastic Deform**, enable **Y-Axis Mirror**, and gently nudge the mesh to better match the reference.

<table width="100%">
  <tr>
    <td width="40%" valign="top">
      <h3>Things to look out for while sculpting:</h3>
      <ul>
        <li>Use <strong>Masks</strong> for precise edits (e.g., adjusting a pinky without affecting the ring finger). To mask a selected area: Edit Mode → hide selection [H] → switch to Sculpt Mode → Mask → Fill Mask → reveal [Alt+H]</li>
        <li>You can't reliably change the roll/rotation of limbs here. If there's a mismatch, handle it in the posing step.</li>
        <li>If the mesh has a neck section, it must fully cover the reference neck to prevent clipping with the head morph.</li>
      </ul>
    </td>
    <td width="30%" align="center" valign="top">
      <strong>Masking</strong><br><br>
      <img src="https://github.com/user-attachments/assets/7e582353-71c5-4f65-8e68-23d983adacdd" width="90%">
    </td>
    <td width="30%" align="center" valign="top">
      <strong>Editing</strong><br><br>
      <img src="https://github.com/user-attachments/assets/9f2add55-c10c-48f7-b25c-9f77b4f8420e" width="90%">
    </td>
  </tr>
</table>

## Step 4: Weighting

* Once the pose closely matches the reference, proceed to weighting it. While doing this, I strongly recommend opening your reference file in a second Blender window for side-by-side comparison (if you've made a separate file of it during preparation). This is a good point to make a backup save.

* On the **Modifier Properties** tab of the new asset, apply the existing armature modifier [Ctrl+A]. This bakes the pose into the mesh, you won’t be able to return to the original skeleton after this.

* **Add Modifier** → **Armature** → Select the reference armature under Objects

* Switch to **Weight Paint** mode. In **Object Data Properties**, you’ll see all vertex groups. Compare them with the reference mesh to understand how they map to Mass Effect bones.

<img width="%45" height="%45" alt="11" src="https://github.com/user-attachments/assets/c4416224-5a3f-4846-b172-b187e57f8472" />

### If the new mesh already has mostly matching vertex groups

* Rename the groups on the new asset to match the closest reference groups.

### If the mesh has too many or mismatched vertex groups

<details>
  <summary>Skip renaming and instead use modifiers to combine and subtract weights.</summary>

* To do this, you need to have vanilla vertex groups in the mesh. you can add them one by one or **Add Modifier** → **Data Transfer** with these settings:

<img width="200" height="260" alt="12" src="https://github.com/user-attachments/assets/1007ed02-cd49-4ae4-994e-2542e265b765" />

> Make sure none of the vertex groups share names between the new asset and the reference before doing this. If that's the case rename the new asset's groups.

* You’ll now have empty vertex groups matching the reference. Use **Vertex Weight Mix** modifiers to combine or subtract weights until they resemble the reference.

| LeftHand | LeftHandIndex1 |
|--------|--------|
| ![](https://github.com/user-attachments/assets/cc2813cb-7c34-4418-87bc-1759b6bac106) | ![](https://github.com/user-attachments/assets/1186efb2-35c7-479f-8d93-dbb8e1ba27c6) |

| Combined |
|--------|
| ![](https://github.com/user-attachments/assets/eb348646-f6eb-4701-8e29-835f22407878) Add a New Modifier → **Vertex Weight Mix**, set **Group A** to be the reference group and **B** to be the weights that'll be combined (or subtracted). On **Vertex Set** select **VGroup B** and **Mix Mod Add** or **Subtract** depending on what you want to do. Add these modifiers until the weights resemble reference's. In the case of the Sample Image, I had to combine all five the LeftHand*1 groups on LeftWrist

</details>

> ### Why are we doing this?
> &nbsp;&nbsp;&nbsp;&nbsp; These assets were weighted by professionals early in the pipeline, and that process can’t be realistically reverse engineered. Leveraging existing weights is faster and far more accurate than manual painting, especially if you’re importing multiple armours with swappable parts from the same source.

* Select the reference armature → **File** → **Import** → **Skeletal Anim (.psa)** and load an animation (for example, `AM_Cheer01.psa`). Now you should be able to preview in real time as you change modifiers or the name of the groups how it looks with animation. For this to work, make sure that the armature modifier is placed at the very end.

<img width="300" height="280" alt="16" src="https://github.com/user-attachments/assets/f803686c-522e-403f-8b54-1374ccbec743" />

* There'll probably be some clipping, there's no way to get rid of them all but these can be fine-tuned by hand. In the armature modifier, next to the drop down icon you'll see **On Cage** and **Edit Mode** are untoggled by default, enable them. This way you'll be able to see the animation in **Edit Mode** and select the clipping areas for wight painting.

<img width="300" height="120" alt="17" src="https://github.com/user-attachments/assets/b78937d7-33f8-4a0f-9704-e6fae2ab68ce" />

| Edit Mode | Wight Paint |
|--------|--------|
| ![](https://github.com/user-attachments/assets/65042f40-72d4-4c8b-9737-623d5595d219) Isolate the clipping geometry | ![](https://github.com/user-attachments/assets/e2d498ba-b47b-4cf0-b619-4f64ad140fba) Enable **Vertex Selection** |

* Now only the selected area will be weight painted. 

* If rigid objects (such as buckles or buttons) seem to be stretching and behaving like cloth, select the rigid geometry and then select a vertex somewhere in the middle of it, then copy weights. This will simulate a more solid material.

<img width="%45" height="%45" alt="20" src="https://github.com/user-attachments/assets/03846b6b-4bc9-49b0-9934-f498e80ce584" />

## Step 5: Sharp Edges

| Without Sharp Edges | With Sharp Edges |
|--------|--------|
| ![](https://github.com/user-attachments/assets/ef266686-6c11-4f19-9a8f-2ba306b61ab2) | ![](https://github.com/user-attachments/assets/817d18ec-f8a0-4ae6-a504-a782c765bc2b) |

* Sharp edges were preserved earlier, but still it's best to double check on **Edit Mode** to see if there are any changes you'd like to make. Don't need to go overboard with this, UE3's rendering is not robust enough to pick up extremely small details anyway.

* UE3 does not read sharp-edge flags. Instead, it treats mesh boundaries as sharp. Add an **Edge Split** modifier and disable **Angle**. This physically splits sharp edges so the engine recognises them.

* Test with multiple animations until you’re satisfied. Once everything looks correct, you can move on to the texture workflow.

# Textures

## Introduction to textures

### Channels

RGBA channels are a way of storing multiple pieces of image inside a single texture. Each texture pixel is made up of four separate values: Red (R), Green (G), Blue (B), and Alpha (A). Together, these values describe the colour and transparency of that pixel, with each channel typically stored as a number between 0 and 255.

The RGB channels define the visible colour by mixing red, green, and blue light in different intensities (i.e. a yellow pixel has a value of full red and full green and zero blue (255,255,0)). The Alpha channel usually controls transparency, where lower values mean more transparent and higher values mean more opaque. In real-time graphics and game development, these channels are often reused to store non-colour data (such as roughness, metallic, or masks), making RGBA textures an efficient way to pack multiple material properties into a single image.

| RGB Combined | Red Channel | Green Channel | Blue Channel | Alpha | 
|--------|--------|--------|--------|--------| 
| ![](https://github.com/user-attachments/assets/f5a006e7-f941-451f-a322-4ace69d92d61) | ![](https://github.com/user-attachments/assets/a3701330-0d71-4292-b293-e409ddddc7ea) | ![](https://github.com/user-attachments/assets/8fbf5cf3-b68d-4ec2-ac10-6a342b26b69e) | ![](https://github.com/user-attachments/assets/01d5b2e5-69c6-41c5-b136-7cd5e79c7b04) | ![](https://github.com/user-attachments/assets/087d8322-a7ec-46f3-aa0c-fdafd15091d2) |

### Texture Types

Different games will store different texture types in different channels, there's no industry standard. This section is for learning what to look for, recognising the texture types and their function. Familiarise yourself with how they look so you can pick them out from assets that are packed in various ways.

<table width="100%">
  <tr>
    <th width="33%" align="center"><strong>Base Colour / Albedo</strong></th>
    <th width="33%" align="center"><strong>Diffuse</strong></th>
    <th width="33%" align="center"><strong>Ambient Occlusion (AO)</strong></th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/ff89fea2-9d09-44fb-a52a-325e8300e02f" width="200"><br><br>
      The base colour texture defines the surface’s raw colour, without lighting, shadows, or reflections baked in. In physically based rendering (PBR), this map should contain only colour information and no shading. It replaces older “diffuse” maps in modern workflows.
    </td>
    <td align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/14239962-4fc6-4a1e-bd8b-c4c25cf8623a" width="200"><br><br>
      A diffuse texture is similar to base colour but comes from older, non-PBR workflows. It often includes baked lighting, shading, or ambient occlusion. Diffuse maps are still common in legacy engines but are generally avoided in modern games.
    </td>
    <td align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/ab20d97f-85d6-4dc6-87ef-297c4a9018be" width="200"><br><br>
      The ambient occlusion map adds subtle shadowing in crevices, corners, and areas where light is naturally blocked. It enhances depth and grounding, especially in real-time rendering. AO is often multiplied with the base colour or applied separately in the shader.
    </td>
  </tr>

  <tr>
    <th align="center"><strong>Normal</strong></th>
    <th align="center"><strong>Roughness</strong></th>
    <th align="center"><strong>Specular</strong></th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/215f10b6-1a98-44e1-9a9d-f9c7e3339460" width="200"><br><br>
      The normal map simulates fine surface detail by altering the direction that light interacts with the surface. It gives the illusion of bumps, grooves, and dents without increasing geometry. Normal maps usually use a bluish colour scheme and store directional data rather than visible colour.
    </td>
    <td align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/4c0fcf7a-3f85-4a90-9ccc-a49f75157c2f" width="200"><br><br>
      Roughness texture controls how smooth or rough a surface appears. Low roughness values produce sharp, mirror-like reflections, while high values create dull, scattered reflections. This map is a core part of PBR workflows.
    </td>
    <td align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/389e02b6-7473-4b0c-b68c-a5727a145bbf" width="200"><br><br>
      A specular map defines how strong and what colour reflections are on a surface. It is commonly used in older or specular-based PBR workflows. In exports from modern games you will likely not find spec maps.
    </td>
  </tr>

  <tr>
    <th align="center"><strong>Metallic</strong></th>
    <th align="center"><strong>Emissive</strong></th>
    <th align="center"><strong>Transparency / Opacity Mask</strong></th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/60966d10-e93d-4116-adf4-4835bc8f51c1" width="200"><br><br>
      Metallic map specifies whether a surface behaves like a metal or a non-metal (dielectric). Metals reflect light differently and inherit their colour from reflections (cubemaps) rather than the base colour. You can recognise these if they're specifically highlighting the metallic parts of the texture.
    </td>
    <td align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/2415255b-2b17-40f9-8e89-8a4106547a9a" width="200"><br><br>
      Emissive (or emission) texture defines areas of a material that emit light visually, such as screens, LEDs, or glowing symbols. Emissive maps are unaffected by scene lighting and can make objects appear self-lit.
    </td>
    <td align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/7be1cb73-f35c-4ff7-84fa-c1418ca0d867" width="200"><br><br>
      Transparency (or opacity) maps control which parts of a surface are see-through. White (or high values) indicate opaque areas, while black (or low values) indicate transparent areas. Masks are commonly used for glass, foliage, and decals. An opacity mask is a binary form of transparency, where pixels are either fully visible or fully invisible. This is commonly used for foliage, fences, or grates, as it is cheaper to render than smooth transparency.
    </td>
  </tr>

  <tr>
    <th align="center"><strong>Tint Mask</strong></th>
    <th align="center"><strong>Phong</strong></th>
    <th align="center"><strong>Cubemap / Environment Map</strong></th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/50499d27-007a-471b-85ae-f4ee6faa768f" width="200"><br><br>
      Tint mask is used to define which areas of a texture can be recoloured dynamically. Different greyscale or colour regions act as masks that shaders use to apply user-defined or engine-defined colours, commonly used to add customisation. It can work with a pattern texture that applies on top of the Tint Map.
    </td>
    <td align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/f6f5a877-c6da-40ef-847d-e80ff7d2eb56" width="200"><br><br>
      Phong texture is often found in legacy engines or older assets, it multiplies over spec to add a sheen effect. You can recognise it by the area it covers having an iridescent effect over it in the game.
    </td>
    <td align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/82f93065-14ad-4048-9290-f4ffbc301b95" width="200"><br><br>
      Cubemaps represent the surrounding environment from a single point in space. It consists of six square faces forming a cube, each capturing a view in a different direction (±X, ±Y, ±Z). It works with a reflective texture.
    </td>
  </tr>
</table>

These are the texture types most commonly used in Mass Effect: <br>
– Normal <br>
– Diffuse <br>
– Specular <br>
– Roughness <br>
– Metallic <br>
– Phong <br>
– Emission

> Complex materials and effects will be covered later.

Metallic, Phong, and Emission are optional. The others are essential. We will now go over the workflow for converting and compiling different texture types to generate others. I prefer using Photoshop to visualise compiled textures, but in this tutorial (except for normal maps), I will use Blender. Everything done via nodes can be replicated in any image editor of your choice.

## Normal

<details>
<summary><em>(Skip this step if your normal map is a solid pinkish-blue)</em></summary>

In Mass Effect, Normal maps store **XYZ** axes in the **RGB** channels.

Let’s assume we have a normal map like this:

| RGB Combined | Red Channel | Green Channel | Blue Channel | Alpha |
|--------|--------|--------|--------|--------|
| ![](https://github.com/user-attachments/assets/51aaab5d-0ed5-40d0-b99b-22805c5d4266) | ![](https://github.com/user-attachments/assets/62f09eba-d49b-42c9-87a0-eced6cb7294c) | ![](https://github.com/user-attachments/assets/dc68b382-3614-4622-91db-0e3dc927009f) | ![](https://github.com/user-attachments/assets/59f6293a-ab5c-4b7b-9e52-a54797515ae9) | ![](https://github.com/user-attachments/assets/0c5f8f3c-b4d6-4900-b661-2cfc712a1e53) |

🟥 **Red Channel (X axis):** Contains side-lit detail, correct as is.

🟩 **Green Channel (Y axis):** Currently empty; will need data from alpha.

🟦 **Blue Channel (Z axis):** Stores out-of-surface information, needs to be inverted.

⬛ **Alpha:** Contains top-down lighting info (Y axis), should be moved to Green Channel.

> Blender’s normal baking can be unreliable for this. It’s better to adjust normals in an image editor: Move the alpha to the Green channel, remove the alpha layer, and invert the Blue channel. 

Depending on the normal map you have you might have to do different things but this is the logic behind it: <br>
– Red Channel should look lit from sides <br>
– Blue Channel should look lit from top/bottom <br>
– Green Channel should look embossed, and mostly white. Some normals won't have Z axis info at all and it can safely be left completely white. <br>
– Alpha should be either completely white or shouldn't exist at all.

</details>

You should end up with textures that look like these:

|  |  |  |
|--------|--------|--------|
| ![](https://github.com/user-attachments/assets/b6e99f49-7f32-42d3-b6de-2751ad48c82d) | ![](https://github.com/user-attachments/assets/7bcff5d6-ae77-47a5-9d46-01245a942916) | ![](https://github.com/user-attachments/assets/1995a785-6569-4fb4-af56-2a8d82543c42) | 


## Diffuse

Assets ported from newer games often only have **Base Color**, which is too flat and bright for Mass Effect. To generate a proper **Diffuse**, you will need **Ambient Occlusion (AO)**.

### Baking AO:

<details>
<summary><em>(Skip this if you already have an AO texture)</em></summary>

You will have to bake AO for every material you have.

> &nbsp;&nbsp;&nbsp;&nbsp; **– Before you start:** <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Separate any overflowing mesh parts (like skirts, butt flaps, or capes). AO calculates shadows from bump maps and surface normals. If overlapping geometry isn’t separated, it will render the surfaces underneath completely black. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Move overlapping UV islands by offset of 1.00 to either side. <br>

<img width="500" height="490" alt="41" src="https://github.com/user-attachments/assets/bf05a702-9164-4bae-8259-ad1e8a696e26" />

* In **Shading**, drag and drop the normal map texture.

* Set **Color Space** to **Non-Color**.

* **Add** → **Vector** → **Normal Map**, and connect it as shown:

<img width="600" height="470" alt="40" src="https://github.com/user-attachments/assets/b074ec23-38fe-433f-8fb6-2baa09f5ebf0" />

* Repeat for all materials. Your asset should now look similar to this:

<img width="%45" height="%45" alt="46" src="https://github.com/user-attachments/assets/7871299c-8799-41f1-8bfe-6d54d7d56f7e" />

* Follow [this tutorial](https://www.youtube.com/watch?v=ChxGAcKO92Y) for baking AO after you've this setup. Remember to hide any separated meshes in the render by clicking the small camera icon next to their layer in the Outliner and make super sure that you've made new texture nodes for every material, and have them selected before baking or it will bake over existing textures.

* Recommended **Render Properties** for high-quality AO:

<img width="415" height="1610" alt="48" src="https://github.com/user-attachments/assets/3e5ff365-121d-422b-af10-67103504f356" />

> If you're not familiar with baking process keep the settings low for testing. Higher settings take longer to bake and if it's a bust it can waste a lot of time.

</details>

You should end up with textures that look like these:

|  |  |  |
|--------|--------|--------|
| ![](https://github.com/user-attachments/assets/93c51886-1289-40f7-8965-181368f9b640) | ![](https://github.com/user-attachments/assets/d27686b4-2c1e-4c50-b06c-3a499da02acf) | ![](https://github.com/user-attachments/assets/187dbbc2-8013-4ef0-8ff5-ad1805a0b339) | 

* Go to **Rendering** and set the **Render Pass** to **Diffuse Light**.

<img width="400" height="380" alt="49" src="https://github.com/user-attachments/assets/6bc9e8a9-9929-402b-99b7-ed9e1f003b26" />

* Set up your nodes to multiply AO over Base Colour, adjusting curves to make the AO effect stronger or weaker as needed.

| Example Node Setup | Base Colour | Base Colour + AO |
|--------|--------|--------|
| ![](https://github.com/user-attachments/assets/994334d6-451d-4ef5-99e3-f99efdd64bcb) | ![](https://github.com/user-attachments/assets/9c7ad658-f9b6-4639-840f-55b41916141f) | ![](https://github.com/user-attachments/assets/1c15494d-be4b-4f62-aa5b-f0cf7f9b9d3d) | 
<table width="100%">
  <tr>
    <td width="60%" align="center" valign="top">
      <img src="https://github.com/user-attachments/assets/2aaf68ce-7a4a-46c0-b0fa-143e2aa7b22b" width="90%">
    </td>
    <td width="90%" valign="top">
      <p>
        A slightly more complex setup might look like this. You’ll need to experiment with the nodes and values to create a diffuse texture that resembles Mass Effect materials. Some useful nodes and functions: <br>
– <strong>Curves:</strong> Adjusts brightness/contrast of textures. <br> 
– <strong>Invert:</strong> Reverses the colors; can also be done in Curves. <br> 
– <strong>Fac (Factor):</strong> Determines how strongly an effect applies. For example, you can apply AO over Base Colour based on Roughness by connecting the texture to the Fac input. <br>
– <strong>Separate/Combine Color:</strong> Splits or recombines RGB channels. <br> 
– <strong>Alpha Straight / Channel-Packed:</strong> Options on the texture node for textures that include alpha channels.
      </p>
    </td>
  </tr>
</table>

* Once satisfied, create a new **Image Texture** node and bake it. This time, select **Diffuse** in the **Bake** dropdown and uncheck **Direct** and **Indirect**.

## Specular

* If you don’t have a specular map, you can usually generate one by inverting **Roughness** and multiplying **AO** over it.

* You can also use a desaturated **Base Colour**, though it’s often unnecessary. Example node setup:

<img width="%45" height="%45" alt="54" src="https://github.com/user-attachments/assets/a44d6fc3-5d14-4add-9d61-ac07f5cd3c8a" />

* Bake the same way as the Diffuse map.

## Roughness

* Roughness textures from newer games can usually be used as-is in Mass Effect.

* When testing in-game, adjust curves or levels as needed to match the desired surface feel.

## Metallic

* If you already have a metal mask, treat it the same way as Roughness.

* If not, you can hand-draw a black-and-white metallic mask for the metal areas and overlay **Roughness** over it.

## Phong

* Create a mask for areas you want to have sheen and multiply **AO** over it.

## Emission

* Emission masks generally work out of the box.

* Mass Effect’s textures tend to be crustier, so adding a slight bloom effect can improve the in-game look.

# Materials

Materials are what tells the engine what to do with all the textures. When we looked at the packed texture images, we saw different maps were stored in separate channels. A material is what reads them.

There are multiple ways they're packed in Mass Effect, and multiple ways to read them to find which works best for your setup. 

## Material setup in Mass Effect

### Master Materials 

**Master Material** is the base material that tells the engine how to render a mesh. 

* In LEX, Master Materials can be identified by `(Material)` next to their name, or by checking the **Metadata** tab; **Class** will be `Engine.Material`. 

* The **Scalar**, **Vector**, and **Texture** parameters a material uses are listed in the material’s `Expressions` array property. 

* To view a parameter name, click the corresponding expression in the material and check its `ParameterName`.

Choosing the right Master Material depends on its intended purpose. For example, a visor material wouldn’t be suitable for clothing, but it could work for a glass necklace.

### Effect Materials 

Each Master Material can have an assigned **USER material**, which is a stack of effects the game plays under specific conditions. 

* Example: When a player uses a biotic effect, it is applied through the USER material linked to its Master Material.

* If a material doesn’t have a USER material, it will remain in its default state.

* USER materials are **pre-compiled** for specific Master Materials and are not interchangeable.

* To find them, search the game’s data for `[materialname]_USER` and ensure the Class is `RvrEffectsMaterialUser`.

### MaterialInstanceConstant (aka Material Overrides) 

A MaterialInstanceConstant is an instance of a Master Material (or its USER stack) that allows you to override specific parameters like colour, texture, or shininess without editing the original.

* They are more efficient because they reuse the Master Material setup.

* Example: Different outfit can use a single Master Material but have multiple texture variants, decals, or tint colours.

* **Note:** They can only override properties defined in the Master Material’s Expressions array.

> Parameters will be expanded on later

## Finding the right material

Suppose we need a material with these features: **RGB Diffuse** (colored diffuse; some tintable materials use grayscale diffuse for paint overlay), **Normal**, **Roughness**, **Metal**, **Specular**, **Phong**, **Emission**, **Skin Mask** (a masked area tinted by the engine’s skin tone parameter; used for exposed hands/arms in outfits)

* Go to **Legendary Explorer** → **Asset Database** → **Materials**, from the **Filter** dropdown → **Filter Materials** → **BoolProperty Filters** → **bUsedWithSkeletalMesh** (this bool does what it says on the tin, we can't use materials that are not set to be used on skeletal meshes on skeletal meshes)

* Ignore the `EffectsMaterials`, try to find something that works on materials named like [ASA/HMM/TUR/QRN/DRL...]_*_MAT 

* If you are not familiar with some common materials that are used in the game, you can instead search from the textures. Look for Spec, Spwr and Spec_Stack textures that seem to have some of the maps you are looking for.

* Let's choose 3 materials and pick apart what they do

**Master Material:** `DRL_THN_LGTa_ALT_MAT`

**MaterialInstanceConstant:** `DRL_THN_LGTa_ALT_MAT_1a`

<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>RGB Diffuse ✔️</th>
    <th>Normal ✔️</th>
    <th>Roughness ✔️</th>
    <th>Specular ✔️</th>
    <th>Metal ✔️</th>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/5f118d17-eda6-4e8b-880a-8da30e88c9d3" width="200"><br>
      DRL_THN_LGTa_ALT_Diff – RGB Channel
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/1b97bf34-b236-4b6b-916b-39859b8144e6" width="200"><br>
      DRL_THN_LGTa_ALT_Norm – RGB Channel
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/ba49fb11-0eb8-46a7-bf59-5d9e6f156091" width="200"><br>
      DRL_THN_LGTa_ALT_Spec – Green Channel
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/127cc5d1-ff35-49b8-a4c5-8f30681f0c76" width="200"><br>
      DRL_THN_LGTa_ALT_Spec – Red Channel
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/a37d98b8-1f40-4503-a27b-0d264d78b89f" width="200"><br>
      DRL_THN_LGTa_ALT_Diff – Alpha Channel
    </td>
  </tr>
  <tr>
    <th>Phong ❌</th>
    <th>Emission ✔️</th>
    <th>Skin Mask ❌</th>
    <th>Specular Add ➖</th>
	<th> </th>
  </tr>
  <tr>
    <td>N/A</td>
    <td>
      <img src="https://github.com/user-attachments/assets/880a6705-0475-4369-b140-44baea62746f" width="200"><br>
      DRL_THN_LGTa_ALT_Spec – Alpha Channel
    </td>
    <td>N/A</td>
    <td>
      <img src="https://github.com/user-attachments/assets/127cc5d1-ff35-49b8-a4c5-8f30681f0c76" width="200"><br>
      DRL_THN_LGTa_ALT_Spec – Blue Channel
    </td>
	<td> </td>
  </tr>
  <tr>
    <td colspan="5"></td>
  </tr>
</table>

<p> </p>

**Master Material:** `TNT_MASTER_MAT_USER`

**MaterialInstanceConstant:** `HMM_ARM_CTHb_MAT_4a`

<table border="1" cellpadding="8" cellspacing="0" width="100%">
  <tr>
    <th width="20%">RGB Diffuse ❌</th>
    <th width="20%">Normal ✔️</th>
    <th width="20%">Roughness ✔️</th>
    <th width="20%">Specular ✔</th>
    <th width="20%">Metal ❌</th>
  </tr>
  <tr>
    <td>N/A</td>
    <td>
      <img src="https://github.com/user-attachments/assets/4ab327b0-6256-4869-885e-57debadeb37a" width="200"><br>
      ARM_CTHb_Nav_Norm_Stack – RGB Channel
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/006dd390-7bb8-45d5-bd6f-96d030281fde" width="200"><br>
      ARM_CTHb_Diff – Blue Channel
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/2603e87b-07f5-426a-afe7-7e9f510f3257" width="200"><br>
      ARM_CTHb_Diff – Green Channel
    </td>
    <td>N/A</td>
  </tr>
  <tr>
    <th>Phong ❌</th>
    <th>Emission ❌</th>
    <th>Skin Mask ✔</th>
    <th>Greyscale Diffuse ➖</th>
    <th>Tint Mask ➖</th>
  </tr>
  <tr>
    <td>N/A</td>
	<td>N/A</td>
    <td>
      <img src="https://github.com/user-attachments/assets/4cedaedc-d8c9-4364-81ef-62957249bc05" width="200"><br>
      ARM_CTHb_Diff – Alpha Channel
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/cfdd7591-4c4b-41c0-8d42-829ad9ad3ddd" width="200"><br>
      ARM_CTHb_Diff – Red Channel
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/8c44fc14-f524-4491-b317-fc58db16271c" width="200"><br>
      ARM_CTHb_Tnt_Mask – RGBA Channel
    </td>
  </tr>
  <tr>
    <td colspan="5"></td>
  </tr>
</table>

<strong>Master Material:</strong> `QRN_ARM_TLI_MASTER_MAT`

**MaterialInstanceConstant:** `QRN_TLI_LGT_ALT_MAT`

<table border="1" cellpadding="8" cellspacing="0" width="100%">
  <tr>
    <th width="20%">RGB Diffuse ✔️</th>
    <th width="20%">Normal ✔️</th>
    <th width="20%">Roughness ✔️</th>
    <th width="20%">Specular ✔</th>
    <th width="20%">Metal ✔️</th>
  </tr>
  <tr>
    <td>      
	  <img src="https://github.com/user-attachments/assets/d1a1a9ee-67b7-4f08-9348-92a1d655a776" width="200"><br>
      PTY_Tali_Bodyb_Diff - RGB Channel
	</td>
    <td>
      <img src="https://github.com/user-attachments/assets/6f93a7dc-7d1e-48b0-a392-d693074def4e" width="200"><br>
      PTY_Tali_Bodyb_Norm - RGB Channel
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/b292fc12-7e4a-4bee-b12f-c95d51831876" width="200"><br>
      PTY_Tali_Bodyb_Spec - Red Channel
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/123feb96-bdc8-45f4-9533-ddac4c8cf004" width="200"><br>
      PTY_Tali_Bodyb_Spec - Green Channel
    </td>
    <td>      
	  <img src="https://github.com/user-attachments/assets/42cf3b81-4b7f-4a7c-8eb0-bd1e065f77bd" width="200"><br>
      PTY_Tali_Bodyb_Spec - Alpha Channel
	</td>
  </tr>
  <tr>
    <th>Phong ✔️</th>
    <th>Emission ✔️</th>
    <th>Skin Mask ❌</th>
    <th>Speaker Emission ➖</th>
    <th> </th>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/bf3c9a9a-8fb6-48a0-9281-7bad06da6335" width="200"><br>
      PTY_Tali_Bodyb_Phong - RGB Channel
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/42dd66c5-8976-4d78-9885-016046946c24" width="200"><br>
      PTY_Tali_Bodyb_Diff - Alpha Channel
    </td>
	<td>N/A</td>
    <td>
      <img src="https://github.com/user-attachments/assets/31cd4597-8c46-45a3-8d12-afcb8bee10a6" width="200"><br>
      PTY_Tali_Bodyb_Spec - Blue Channel
    </td>
    <td> </td>
  </tr>
  <tr>
    <td colspan="5"></td>
  </tr>
</table>

> In certain textures you might find blank channels. They might have a utility that's left empty because the asset doesn't need it but to figure out whether they do anything you'd have to test them manually in-game. Some of those might also need proper material overrides to be set in MaterialInstanceConstant to show up. You can check the master material's `Expressions` array to get a better idea, however some of those are left as `None`.

There are no materials in LE2 that has all of these capabilities but the last one seem to have most of it. To make it work, we need to separate the materials in the mesh so the skin part can use seperate material.

<details>
<summary><em>(Skip this part if you know how to separate mesh materials)</em></summary>

* Open your mesh in Blender.

* In **Edit Mode**, select the area that has (in this example) skin. 

* Go to **Material Properties** tab and click `+` to add a new material (name is irrelevant for UDK).

* With skin area selected, click **Assign**.

* After importing your new mesh to LEX don't forget to add a new material for it on **Binary Interpreter**'s `Materials` array

</details>

* After setting up your mesh and material in your package, repack the textures you have to the appropriate channels for the material you've selected.

* In this tutorial it'll be `QRN_ARM_TLI_MASTER_MAT` which has texture types packed as follows:

**Diff:** RGB=Diffuse, Alpha=Emission <br>
**Norm:** RGB=Normal, Alpha:N/A <br>
**Spec:** Red=Roughness, Green=Spec, Blue=Speaker Emission, Alpha=Metallic <br>
**Phong:** RGB=Phong, Alpha=N/A

Below are examples of how **Specular**, **Roughness**, **Metallic**, and **Phong** values simulate different fabric materials in Mass Effect.

<table>
  <tr>
    <td align="center">
      <strong>Leather</strong><br>
      <img src="https://github.com/user-attachments/assets/190a8128-7599-4a1f-bfbc-59f20117ea9d" width="250"><br>
      <img src="https://github.com/user-attachments/assets/0049b213-d571-436d-835d-3c9d2561b27b" width="250">
    </td>
    <td align="center">
      <strong>Suede</strong><br>
      <img src="https://github.com/user-attachments/assets/e5ef99ee-18ef-491e-868c-5b661b659d49" width="250"><br>
      <img src="https://github.com/user-attachments/assets/d6bf8546-afa6-4146-85df-2aa650a671c1" width="250">
    </td>
    <td align="center">
      <strong>Latex</strong><br>
      <img src="https://github.com/user-attachments/assets/149644c9-5f81-4733-848d-c0940db992f6" width="250"><br>
      <img src="https://github.com/user-attachments/assets/0594ffef-fb17-47ee-8d3c-87a570ae4ce9" width="250">
    </td>
    <td align="center">
      <strong>Cotton</strong><br>
      <img src="https://github.com/user-attachments/assets/58e8db7d-8362-4bc2-8e9d-e91ce9f8c550" width="250"><br>
      <img src="https://github.com/user-attachments/assets/cdf09d28-3da4-477f-b70a-be7dccb45399" width="250">
    </td>
  </tr>

  <tr>
    <td align="center">
      <strong>Velvet</strong><br>
      <img src="https://github.com/user-attachments/assets/6519aade-e318-436f-a75f-798adac40cf2" width="250"><br>
      <img src="https://github.com/user-attachments/assets/6cf7ca17-6943-48b6-b068-45455ab23635" width="250">
    </td>
    <td align="center">
      <strong>Silk</strong><br>
      <img src="https://github.com/user-attachments/assets/c7b0dcb2-b5f3-482b-b178-6d9731952f38" width="250"><br>
      <img src="https://github.com/user-attachments/assets/bcc05219-0b89-47de-9e39-354bb7dca602" width="250">
    </td>
    <td align="center">
      <strong>Metallic Foil</strong><br>
      <img src="https://github.com/user-attachments/assets/b4dedcc5-60d2-46dd-a4c7-5d706097ae57" width="250"><br>
      <img src="https://github.com/user-attachments/assets/438df70d-cfdc-4a9b-9519-9dd651a46968" width="250">
    </td>
    <td></td>
  </tr>
</table>

## Parameters

`QRN_ARM_TLI_MASTER_MAT` material has the following parameters. Parameter names vary between materials, but overall remain similar enough to understand.

### Vector Parametres

Multi-value parameters, usually RGBA (represented as `255,255,255,1`). They are most often used for colours, tints, or multi-channel values like colour masks or emissive colour.

* `QRN_ARM_ALL_Emis_Colour_Vector`: Colour of the emission. <br>
* `Phong_Spec_Color`: Colour of the sheen. <br>
* `Spec_Color`: Colour of shine - the change is very weak. <br>
* `cune_map_tint`: Tint shift for the cube map. The typo is in the game.

### Scalar Parametres

Single numeric values (floats). They are typically used to control intensity or strength, such as roughness, metallic amount, emissive power, opacity, or blend factors.

* `QRN_Talk_Scalar`: Controls the intensity of the Quarian speaker emission (blue channel of spec stack texture). This effect works with FaceFX and needs to be left 0 unless it's for a quarian. <br>
* `None`: Controls the intensity of emission (alpha channel of diffuse texture). <br>
* `Phong_Spwr`: Clamps Phong strength. Higher values make the sheen more localised(example image: Velvet); lower values spread it out (example image: Silk). <br>
* `Spec_Add`: Adjusts overall specular intensity. Since it affects the entire texture, it’s recommended to leave this at default and modify specular strength in the texture instead. <br>
* `Spec_Pwr`: Clamps specular strength. Higher values concentrate shine in folds; lower values spread it more evenly. <br>
* `cube_map_intensity`: Controls reflection intensity on metallic parts. <br>
* `fresnel_clamp_value`: Fresnel clamp for edge highlights (fake back-lighting). Lower values make edge shine spread out more.

### Texture Parameters

Texture slots that accept texture assets. 

* `QRN_ARM_ALL_Norm_Stack`: Normal map <br>
* `QRN_ARM_ALL_Spwr_Stack`: Specular stack <br>
* `QRN_ARM_ALL_Diff_Stack`: Diffuse stack <br>
* `CubeMap`: Cube map

> `Phong`: Phong texture is a constant on _this material_. It can't be edited by MaterialInstanceConstant. To use a unique Phong texture for an outfit, you must create a copy of the Master Material and its USER material. For other materials, texture parameters may be editable via overrides.

## Tintable Materials

There are two major tintable Master Materials in **LE2**, each with different capabilities.

* `TNT_ARM_MASTER_MAT` - The primary tintable material. It supports **multiple tint channels**, **stripe overlays**, and **skin masking**. 

* `GTH_TNT_MASTER_MAT` - Supports **RGB diffuse**, **emission**, and **stripe overlays**, but is limited to a **single tint channel** and **does not support skin masking**.

In this case, I don't have RGB diffuse so I will choose `TNT_ARM_MASTER_MAT`. If you have RGB diffuse and only need one tint channel you can use `GTH_TNT_MASTER_MAT`.

* Its textures are packed as follows:

**Diff:** Red=Diffuse, Green=Specular, Blue=Toughness, Alpha=Skin Mask <br>
**Norm:** RGB=Normal, Alpha:N/A <br>
**Tint:** Red=Tint Mask 1, Green=Tint Mask 2, Blue=Tint Mask 3, Alpha=Tint Mask 4
**Stripe:** Red=Stripe Mask 1, Green=Stripe Mask 2, Blue=Stripe Mask 3, Alpha=Metal

`TNT_ARM_MASTER_MAT` has following parameters:

**Scalar Parameters**
       
* `TNT_Desaturation_Scalar`: Amplifies desaturation. <br>
* `TNT_Spec_Control`: Specular strength. <br>
* `CubeMap_Intensity_Scalar`: Cube map intensity.

**Vector Parameters**

* `TNT_Param_01`: Which channel of the tint mask the first colour will pull from (i.e. 255,0,0,0 will apply the mask packed in Red channel). <br>
* `TNT_Colour_01`: Colour of the area masked by `TNT_Param_01`. <br>
* `TNT_Param_02`: Which channel of the tint mask the second colour will pull from. <br>
* `TNT_Colour_02`: Colour of the area masked by `TNT_Param_02`. <br>
* `TNT_Param_03`: Which channel of the tint mask the second colour will pull from. <br>
* `TNT_Colour_03`: Colour of the area masked by `TNT_Param_03`. <br>
* `TNT_Colour_04`: Colour of the area masked by tint mask's alpha channel. <br>
* `TNT_Param_Stripe`: Which channel of the stripe mask will be used. <br>
* `TNT_Stripe_Colour`: Colour of the area masked by `TNT_Param_Stripe`. <br>
* `TNT_Base_Spec`: Specular shine colour. <br>
* `SkinTone`: Skin tone colour, remove it from your material override for engine-defined values to apply. <br>
* `SkinLightScattering`: Under glow of the skin tone, remove it from your material override for engine-defined values to apply.

**Texture Parameters**

* `TNT_Stripe`: Stripe mask texture. <br>
* `TNT_Diff_Stack`: Diffuse stack texture. <br>
* `TNT_Tint_Stack`: Tint mask texture. <br>
* `CubeMap`: Cube map. <br>
* `TNT_Norm_Stack`: Normal map texture.

<p align="center">
  <img src="https://github.com/user-attachments/assets/71cc09c0-98dd-4d9b-98b4-07325b418388" width="48%" />
  <img src="https://github.com/user-attachments/assets/63aeec65-3d64-4dff-90f9-07e9e3ff359c" width="48%" />
</p>

> Tint is multiplied over the diffuse, and stripe is always applied on top of the tint.

# Get Jiggy With It!

Some materials have special effects that can be used for more advanced setups, these materials won't have diffuse, spec, roughness etc. capabilities and needs the mesh parts to be seperated for use. 

What do I mean?

If you look at Avina's material `VI_ARM_NKD_Master_Mat` you'll see that a lot of funky things going on: There a pulsing lights, scrolling text and transparent surfaces. These can be edited and used for your purposes.

There's a list of some materials in LE2 that can be used with Skeletal Meshes and have special effects: `VI_ARM_NKD_Master_Mat` `DataPadScreen_TEMP_VFX_Mat` `Visor_Hologram` `Visor_Alt_Hologram`

