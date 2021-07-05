Hello there,  
The goal of this guide is to help you understand the basics and not so basics of camera modding for Mass Effect 3.  

This guide has been written and tested with Mass Effect 3, but it's probably also applicable to the Legendary Edition version, and for the other games as well. However, more testing is required.

## Content
- [The Basic Concepts](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#the-basic-concepts)
    - [Types of Cameras](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#types-of-cameras)
    - [Opening the InterpData](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#opening-the-interpdata)
    - [Add/Remove/Reorder Keys/Items in a Track](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#addremovereorder-keysitems-in-a-track)
    - [Changing Values](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#changing-values)
- [The InterpGroupDirector](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#the-interpgroupdirector)
    - [Camera Switching](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#camera-switching)
    - [Depth of Field](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#depth-of-field)
- [Switch Cameras](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#switch-cameras)
    - [What is a BioStage?](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#what-is-a-biostage)
    - [Choosing a Switch Camera](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#choosing-a-switch-camera)
- [Matinee Cameras](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#matinee-cameras)
    - [Position and Rotation](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#position-and-rotation)
    - [Getting Precise Camera Position and Rotation](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#getting-precise-camera-position-and-rotation)
    - [Field of View](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#field-of-view)
- [Other Topics](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#other-topics)
    - [Controlling Interpolation](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#controlling-interpolation)
    - [Identifying Available Matinee Cameras](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#identifying-available-matinee-cameras)
    - [Adding a New Matinee Camera](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#adding-a-new-matinee-camera)
    - [Adding the InterpGroupDirector](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#adding-the-InterpGroupDirector)
    - [Adding the Conversation InterpGroup](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#adding-the-conversation-interpgroup)
    - [Controlling Dialogue Wheel Cameras](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#controlling-dialogue-wheel-cameras)
        - [Dialogue Wheel with Switch Camera](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#dialogue-wheel-with-switch-camera)
        - [Dialogue Wheel with Matinee Camera](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#dialogue-wheel-with-matinee-camera)
    - [Dealing with Camera Clipping](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#dealing-with-camera-clipping)
        - [Clipping During Matinee Cameras](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#clipping-during-matinee-cameras)
        - [Clipping During Switch Cameras](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#clipping-during-switch-cameras)
    - [Adding a BioStage](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#adding-a-biostage)
        - [Disabling Blocking Volumes](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#disabling-blocking-volumes)
    - [Creating Linear Camera Motion Across Multiple InterpDatas](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#creating-linear-camera-motion-across-multiple-interpdatas)
        - [Linear Camera Motion with Dedicated Tool](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#linear-camera-motion-with-dedicated-tool)
        - [Linear Camera Motion with Remote Camera](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#linear-camera-motion-with-remote-camera)
    - [Alternate Method for Targeting Matinee Cameras](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#alternate-method-for-targeting-matinee-cameras)
    - [EXPERIMENTAL: BioStage Editing](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#experimental-biostage-editing)
        - [Making It Unique](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#making-it-unique)
        - [Moving Nodes and Switch Cameras](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#moving-nodes-and-switch-cameras)
        - [Refining the Switch Cameras](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#refining-the-switch-cameras)
- [Miscellaneous](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#miscellaneous)
    - [Setting up the Coalesced for Camera Editing](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#setting-up-the-coalesced-for-camera-editing)
    - [Editing While the Game is Running](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#editing-while-the-game-is-running)
    - [Loading a Save While in a Conversation](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#loading-a-save-while-in-a-conversation)
- [Related Guides](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#related-guides)
- [Final Words](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#final-words)

# The Basic Concepts
Before we begin, let's clear some basic concepts to get a general idea of what is what.  

## Types of Cameras
In the games, cameras appear in two types of situations: _Animcutscenes_ and _BioConversations_.  
_Animcutscenes_ are cinematic situations, done in-game, where the player has no control or interaction. Editing them is not covered by this guide.  
_BioConversations_, on the other hand, are cinematic situations where conversations happen and the user may have input either in the form of dialogue choices or paragon/renegade interrupts. Sometimes no interaction happens, but generally this a sign of them. These can be _Ambient conversations_, where no camera work happens, or enter into _Conversation mode_, where camera work does happen.  

In _BioConversations_ there are three types of cameras:
1. **Switch Cameras:** These are pre-built cameras with their position and other values already set in the _BioStage_. Think of them as premade cameras you can choose from. These can not be directly manipulated, but you can select which "angles" to use, so they provide a quick and simple solution for camera work.  
2. **Matinee Cameras:** These are cameras for which you can control their position, rotation, and FOV. Given that you can control them manually, these are the ones you can get the most out of, but take the most effort out of the cameras we've discussed.  
3. **Behavior cameras:** If in a conversation there is no _BioStage_ (more on them later), or the _BioStage_ has no valid _Switch Camera_, or there is no _BioStage_ nor _Matinee Camera_, _Behavior cameras_ will be used. These are cameras automatically created by the game to show the appropriate things. We have no control over them at all. 

## Opening the _InterpData_
To do anything with the _switch_ or _matinee_ cameras you need to open the _InterpData_ that is played during the piece of dialogue you want to edit. To put it in simple terms, an _InterpData_ is a container that can hold the controls for stuff related to the dialogue, cameras included.  

To know which file contains the dialogue, start the conversation, then type `profile conversation` into the console. This will display information related to the conversation. Then take a note of the first piece of text after `Kismet Action`:  

![Figure 0](https://i.imgur.com/vpsaOcd.jpg)  
_Figure 0_  

That is the name of the file that triggers the dialogue sequence. The actual dialogue is in a file of that name, plus `LOC_INT` at the end. In our case, the dialogue will be in `BioD_End001_481HubGeth_LOC_INT.pcc`. 
Now open this file with the **Dialogue Editor** tool, and you'll find a screen like the following:  

![Figure 1](https://i.imgur.com/AD8L6Ln.jpg)
_Figure 1_  
_A more in-depth explanation of the Dialogue Editor can be found in the [Overview of the Dialogue Editor](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Overview-of-the-Dialogue-Editor) guide, by beccatoria._

From there, select the dialogue node you want to edit, and then click on the marked icon in the image above, which will open its associated _InterpData_ in the **Interp Viewer** tool. You'll end up with a window that will look like the following, minus or plus some extra elements:  

![Figure 2](https://i.imgur.com/eGIiNPR.jpg)
_Figure 2_

There you can see the following:  
1. **The InterpGroups area.** This area displays the _InterpGroups_ that the _InterpData_ references. An _InterpGroup_ is like a sub-container inside the _InterpData_ for different related _InterpTracks_.
2. **The Conversation InterpGroup.** For our purposes, this _InterpGroup_ is where you'll be able to switch between _switch cameras_, but it's also used to play audio lines, and/or control actor animations and related things.
3. **The InterpGroupDirector.** This group is responsible for controlling which _matinee camera_ is active, switching between _matinee cameras_ and the _Conversation_ group, and controlling the _Depth of Field (DOF)_.
4. **The Camera InterpGroup.** Every one of these (there can be multiple) controls one camera actor, which is what we call a _matinee camera_. Inside this group, you can control the position, movement, and _Field of View (FOV)_ of the _matinee camera_.
5. **The Interpreter.** This area displays the _InterpDatas_, _InterpGroups_, and _Tracks'_ properties. What is displayed depends on what you have selected. When launching from the **Dialogue Editor**, you'll see the _InterpData's_ properties.
6. **The InterpData list.** A list of all the _InterpDatas_ contained in the file, which you can use to quickly switch between them if you know their number.  

**UPDATE:** In the newest versions of the tools the `Interpreter` tab has been renamed to `Properties`, but I ain't taking literally around 100 new screenshots, so keep that change in mind xD.

A lot of the time, _InterpDatas_ will only have the _Conversation_ group, which means that only _switch cameras_ are being used in them. You can go to the [Other Topics](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#other-topics) section to learn how to add the _InterpGroupDirector_ and _matinee camera_ groups if you don't want to just rely on _switch cameras_.

## Add/Remove/Reorder Keys/Items in a Track
Through this guide we'll find multiple arrays that hold the _Items_ that control things like which camera is active, their position, rotation, and other similar things, like these:  

![Figure 3](https://i.imgur.com/PtSkgzJ.png)  
_Figure 3_

In order to not repeat the same concept multiple times, let's learn how to add, remove, and reorder array items. If you don't completely understand this right now don't worry, you can always come back later to take another look.  

To add a key, click on your desired array, and then in the _Interpreter's_ toolbar, you should see an option that says "Add Array Element", click on it.

![Figure 4](https://i.imgur.com/K9BiuCf.png)  
_Figure 4_
 
This will add a new array element to the end of the array, with the same values as the last element. You can then edit it to the values you want it to have.  

To reorder the array items, click on the element, and then on the toolbar click on the up and down arrows.  
To remove an item, click on the item, and from the toolbar click on "Remove Array Element".  

![Figure 5](https://i.imgur.com/YnbJdlX.png)  
_Figure 5_  

## Changing Values
If you find a value that you want to tweak, changing it is pretty simple.  

![Figure 6](https://i.imgur.com/VsDBosT.jpg)  
_Figure 6_

1. Click on the property you want to change.
2. Input the new value in the toolbar, or select it from the dropdown.
3. Click on set.

Pay special attention to the _Index_. In this example, a camera group named `Cam1` is not the same as `Cam`, with index 2, which is displayed as `Cam_1` (the index is 0-based).

# The InterpGroupDirector
This is the _InterpGroup_ where you switch between _matinee cameras_, go back and forth between them and the _Conversation_ group, and control the _DOF_.  

If you expand this group, the following _InterpTracks_ will be displayed:

![Figure 7](https://i.imgur.com/ecJY2IR.png)  
_Figure 7_

1. **The InterpTrackDirector track:** This is where you control which camera is active and when.
2. **The BioEvtSysTrackDOF track:** Here is where the Depth of Field (DOF) is controlled.
3. **The track's keys:** These are the points in the timeline where values are set to happen. Multiple keys allow for different values to be set.
4. **The InterpTrackEvent:** These, along with other tracks, are tracks that may or may not be present in your group. They allow for more specific effects like fades, rumbles, opening doors, and others.

## Camera Switching
Clicking on the _InterpTrackDirector_ track will reveal the following properties in the interpreter area:  

![Figure 8](https://i.imgur.com/49ggVWo.png)  
_Figure 8_  

The important part here the `CutTrack` array, which is where you can set the keys to control the camera switching. Inside an `Item` of the `CutTrack` you'll find:
1. **TargetCamGroup:** Here you have to input the exact name of the _matinee camera_ group that you want to be active at that key in time (the group should be in the same _InterpData_). Alternatively, if you want to display the _switch camera_ selected in the _Conversation_ group, you can set the property to "Conversation".
2. **Time:** Controls when the game is gonna switch to the given camera.
3. **TransitionTime:** This sets the length of the transition between the previous camera and the current one. A value of 0 seconds makes the change instantaneous, while a higher number of seconds makes the transition longer. This transition is done by moving the previous position of the camera until it matches the current one, rather than by a fade in/out or a blend.
4. **bSkipcameraReset:** Setting this property to true makes it so that the camera actor won't return to its default position once the _InterpData_ is over. Most of the time it's better to leave this as false to avoid weird bugs or not knowing why the camera is in X or Y position.  

Now you can change or add new items and the game will activate those cameras at the appropriate times.

## Depth of Field
The Depth of Field controls the area in focus and the area out of focus.  
This can be edited from the _BioEvtSysTrackDOF_ track.  

![Figure 9](https://i.imgur.com/W0XwaR4.png)  
_Figure 9_

From here you can add and edit any of the DOF items inside the `m_aDOFData` array.  
The properties you can control are the following:  

![Figure 10](https://i.imgur.com/4qAojBQ.png)  
_Figure 10_  

1. **fFocusDistance:** The distance from the camera to the center of the focused area. A higher value pushes the focused area away from the camera.
2. **fFocusInnerRadius:** The radius of the area in focus. A higher value makes the area bigger.
3. **fFallofExponent:** In theory it controls how abrupt or gradual the focused area extends/ends at the edge of its area. However, its effects are either not entirely clear or a bit too subtle, but lower values seem to reduce the focused area.
4. **fMaxNearBlurAmount:** The amount of blur between the center of the focused area and the camera. It can go from 0 to 1, where 0 is no blur and 1 is max blur.
5. **fMaxFarBlurAmount:** Similar to `fMaxNearBlurAmount`, but it affects the area from the center of the focused area and away from the camera.
6. **fBlurKernelSize:** Controls how strong the blur is in the affected areas.
7. **fInterpolateSeconds:** Controls how long it takes for the item's values to be at full effect. It serves as a transition from the previous DOF item to the current one. A value of 0 seconds will make the change instantaneous, while a bigger number of seconds allows for a transition. Keep in mind that the transition will begin before the item, and end at the item's time. So a value of 2 seconds will start transitioning 2 seconds before the item.
8. **bEnableDOF:** Enables/disables the DOF for that key.
9. **vFocusPosition:** In theory it should control the position, in the `X`, `Y`, and `Z-axis`, of the focused area from the center of it. However, changes to these don't seem to show any change.
10. **cModulateBlurColor:** Its effects are unknown.  

Here's a visual help for the effects of these values:  

![Figure 11](https://i.imgur.com/ATVkrqF.png)  
_Figure 11_  

![Figure 12](https://i.imgur.com/YaG1Htm.jpg)  
_Figure 12_  

# Switch Cameras
These are the easiest cameras to use because their information is already set, and all you need to do is select the proper one. However, this advantage is also their drawback, they are already prebuilt in the _BioStage_, so you can't change their values. But, in order to truly get all of this, let's first understand what a _BioStage_ is.  

## What is a BioStage?  
When dialogue occurs between actors, either in an _ambient conversation_ or in _conversation mode_, the game can have them perform the dialogue where they stand, and create automatic _behavior cameras_ (in _conversation mode_), or it can have a _BioStage_.  
This, like the name suggests, is a sort of stage that contains _Nodes_ and _switch cameras_. These nodes are predetermined locations where actors can stand and be set at. The _switch cameras_ are cameras set at specific angles to focus on the nodes.  
In-game we do not have a way of visualizing where the nodes or _switch cameras_ are, aside from trial and error, but here is how a _BioStage_ looks like when exported and viewed in a 3D modeling program like Blender:  

![Figure 13](https://i.imgur.com/c1hmuKM.jpg)  
_Figure 13_

The **blue triangles** are a representation of the _nodes_ (not all nodes have them), and the **brown bones** are the _nodes_ themselves and _switch cameras_. A _BioStage_ can contain more than two nodes, either to have more actors set at specific places or because through an animation you want the actors to reach those nodes and be set in them with _switch cameras_ ready to focus on them.  
The **red rectangle** is the boundary area of the stage, which can sometimes lead to collision issues if it clashes with a _blocking volume_, but more on that in the [Adding a BioStage](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#adding-a-biostage) section.  

To figure out what _BioStage_ your dialogue is using and what nodes your actors are into, in-game start the conversation you want to edit, open the console and input the `playersonly` command to freeze the game (this is not really required, but it is helpful to have things frozen). Then open the console again and input `profile conversation`. This will display on-screen information related to the conversation like the following:  

![Figure 14](https://i.imgur.com/WAWY3nd.jpg)  
_Figure 14_

The information we care about is the one surrounded in colored boxes after `Kismet Action`:  
1. **Light-blue box:** This is the name of the file that contains the _BioStage_. Most of the time it's the "base" file of the conversation, meaning that if the conversation is in the `BioD_Something_LOC_INT.pcc` file, then the _BioStage_ will be in `BioD_Something.pcc` one.  
2. **Green box:** The location of the sequence in the file. If you open it with the **Package Editor** tool this is the exact package path, but if you open it via the **Sequence Editor** you can ignore the `TheWorld.PersistentLevel` part.  
3. **Blue box:** The nested sequence that has the relevant elements.
4. **Purple box:** The name of the sequence object that starts the conversation.
5. **Red box:** The nodes in which the actors are placed. Keep these in mind for choosing which cameras to use, which we'll talk about in the next point. 

Now that you know in what sequence your _BioStage_ is, search for it in the **Package Editor** and then open it in the **Sequence Editor**, or more easily, open the file with it directly and look for the _StartConversation_ object.  
Once you find it you will have something like the following:  

![Figure 15](https://i.imgur.com/HYUbL98.jpg)  
_Figure 15_

The colored boxes are referring to the same things as in _Figure 14_. And surrounded by black and numbered are:  
1. The _BioStage's_ tag name. `ST_citpres_tali_talk1_d` in this case.  
2. The _BioStage's_ object name (click on the object from **point 1** to get this). The previous thing was the tag name, which we'll use later, but this is the name of _BioStage_ object itself.  

After getting this information, open the file in the **Package Editor** and go into the `Tree View` tab.  

Let's first take a look at the _BioStage_ object, which is located inside `TheWorld.PeristentLevel`, so find it and then click on it. You should see something like this:  

![Figure 16](https://i.imgur.com/4jPfGhF.jpg)  
_Figure 16_

On the _Interpreter_, you can see the _BioStage's_ location and rotation. This dictates where it is located in the level. You can also see the `tag`, which is what was used in the **Sequence Editor**.  

Now let's take a look at the _BioStage_ itself. The easiest way to find it is, from the Tree View, to type the tag's name into the search box and click "Search". This should directly take you to the _BioStage_.  

![Figure 17](https://i.imgur.com/3oGMCAW.jpg)  
_Figure 17_

On the _Interpreter_ you can see the _BioStage's_ properties. From which _m_aCameraList_ is the one we care about since it contains the list of available _switch cameras_ and their properties. You can safely ignore any other properties since we won't be messing with them.  

Also, on the left, right under `(Exp) 780 ST_citprs_tali_talk1(BioStage)` is the _SkeletalMesh_, which is the 3D mesh that has the nodes and bones that were shown in _Figure 13_. If you click on it, go to the _Binary Interpreter_ tab, and expand its `RefSkeleton` part, you can see the name of the nodes and cameras it contains.  

![Figure 17.5](https://i.imgur.com/X7QTIYv.jpg)  
_Figure 17.5_  

Now that you know what the _BioStage_ elements look like, in the future, you can look for it directly in the **Package Editor** without having to go into the **Sequence Editor**, but we've gone through the longer route to show all the basics.  

## Choosing a Switch Camera  
Having learned what a _BioStage_ is, we can talk about how to choose the _switch cameras_ and switch between them.  

Operations on _switch cameras_ are done in the _BioEvtSysTrackSwitchCamera_ track inside the _Conversation InterpGroup_. Expanding one and clicking on the proper track will reveal its properties:  

![Figure 18](https://i.imgur.com/Cy4TL0p.jpg)  
_Figure 18_

1. **The m_aCameras array:** An array that contains the Items that decide which _switch camera_ is used.
2. **The m_aTrackKeys` array:** An array whose items control when the items in the `m_aCameras`array occur in time. The number of items in this array must correspond to the one in the previous one, in the same order.
3. **nmStageSpecificCam:** Here's where you write which _switch camera_ to use for that item.
4. **bForceCrossingLineOfAction:** Setting this to true should, in theory, allow the camera to cross the action line between the characters, but its exact behavior is unknown to me at the time of writing this guide.
5. **bUseForNextCamera:** Setting this to true will queue the _switch camera_ to take effect after the _InterpData_ ends. Why would one want to enable this behavior is covered in the [Controlling Dialogue Wheel Cameras](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#controlling-dialogue-wheel-cameras) section.  

You may be wondering how can you know which _switch cameras_ you have available, what do their names mean, and how to know how they look.  
 
To know which ones are available you have to check the items in the `m_aCameraList` array, which are part _BioStage_ object. After getting to the object and expanding the list in the **Package Editor**, as seen in the _BioStage_ section, you'll see their following properties:  

![Figure 19](https://i.imgur.com/PjIsaM5.jpg)  
_Figure 19_

1. **tDOFData:** The DOF values for this camera. Inside of it, you can find the `fFocusInnerRadius` and `fFocusDistance` values.
2. **nmCameraTag:** The name tag of the camera. This is what you want to input into the _BioEvtSysTrackSwitchCamera_. Do note that the last number of the tag is set via the index, rather than the name itself.  
![Figure 19a](https://i.imgur.com/zdkVT8W.jpg)
3. **fFov:** The FOV value of the camera.
4. **fNearPlane:** Determines the radius around the camera that will erode (clips) other objects that may obstruct it. The lower the value the fewer objects that will be affected. Usually, this value will be set to 0 or a very low value, but if it has a higher one and it's affecting your scene in undesired ways, check the [Dealing with Camera Clipping](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#dealing-with-camera-clipping) section. By the way, actors are also affected by this setting, including Shepard.
5. **bDisableHeightAdjustment**: Usually _switch cameras_ adjust for the height of the actors, but you can use this property to disable that behavior.

**An important note:** While it's certainly possible to edit all of these properties, due to how the game handles memory and clones of the same object, it's better to leave them as-is if you don't want to be surprised by the changes affecting other conversations as well unless you change the name of the _BioStage_ in all of its occurrences in the file, which would make it unique. We won't be covering this since for the situations where you'd want to edit them, it's probably better to just use a _matinee camera_.  

Knowing which _switch cameras_ are available, let's proceed to understand what their name means.  
A _switch camera'_ name follows a name pattern of `camX_Y_Z`, where `X` is the node number at which the camera is looking, `Y` is the node number from which the camera is looking, and `Z` is a number (set by the index) to differentiate between multiple cameras looking at the same node from the same node.  
To give an example, `cam2_1_4` would be a camera looking at node 2 from node 1, and possibly being the fourth one set with this configuration. We say possibly because sometimes for some reason you'll have non-consecutive numbers, like `cam2_1_1`, `cam2_1_2`, `cam2_1_3`, and `cam2_1_21`.  

So far we know which _switch cameras_ area available, and how to know which ones you may be interested in based on their name and the nodes your actors are set into. However, to know how the angles will actually look like there's no other option than to try them in-game.  
A very simple way to do this is to set keys for all the available _switch cameras_ in a single _InterpData_, and then run it in-game and take screenshots/videos of how they look.  

Before concluding this section, one last thing that you need to know is that if you just want to use one _switch camera_, your _InterpData_ does not have a `BioEvtSysTrackSwitchCamera` in the conversation group, and you don't want to bother adding one, you can choose a _switch camera_ by using the `Camera Intimacy` setting of the dialogue nodes in the **Dialogue Editor**:  

![Figure 20](https://i.imgur.com/nrsjyfS.jpg)  
_Figure 20_

Here you have to set the last number of the _switch camera_ name, with the caveat that the node from which it looks and the one it looks at (the first two numbers in the _switch camera_) will be decided by what node the dialogue bit happens in.  
Usually, a _Reply Node_ will look from the _BioStage_ node of whoever is the owner of the conversation, to the _BioStage_ node of whoever is the listener (usually the Player); while an _Entry Node_ will usually look from the _BioStage_ node of whoever is the listener (usually the Player), to the _BioStage_ node of whoever is the owner.  

# Matinee Cameras
This type of camera is the one for which you can control their position, rotation, and FOV.  
To get a bit more of a technical understanding, _matinee cameras_ are actors, just like the player or any of the actors that appear in a conversation, but without a visible mesh. So, you can control their position and rotation and then "look through their eyes".  
What we're gonna explore is how to control them from and during our _InterpDatas_ (their position, rotation, and FOV, get reset after the _InterpData_ ends).  

While you can switch to different _switch cameras_ (pun intended) from a single track in the _Conversation InterpGroup_, for each _matinee camera_ you want to use you'll need a new _Camera InterpGroup_. We'll cover how to add new ones in the [Ading a new Matinee Camera](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#adding-a-new-matinee-camera) section, and right now will limit ourselves to work with only existing _Camera InterpGroups_.  

Opening an _InterpData_ that contains a _matinee camera_ and its group, the following elements will be displayed:

![Figure 21](https://i.imgur.com/ubQEX70.jpg)  
_Figure 21_

1. **m_nmSFXFindActor:** The _matinee camera_ actor's tag name. In simple words, the name of the _matinee camera_ to control.
2. **GroupName:** The name of the _InterpGroup_. It's good practice to keep it the same as the _matinee camera_ name to avoid future confusion, but it can be different from the actor.
3. **The InterpTrackMove track:** The track that controls the position and rotation of the camera.
4. **The FOVAngle track:** The track that controls the Field of View _(FOV)_ of the camera.

Remember that both the `m_nmSFXFindActor` and the `GroupName` can have indexes reflected in the name, so **Cam1** is not the same as **Cam**, with index 2.  

## Position and Rotation
Click on the _InterpTrackMove_ track of your chosen camera, and you'll see the following:

![Figure 22](https://i.imgur.com/zlRPmOO.png)  
_Figure 22_  

1. **PosTrack:** This track contains the controls for the camera's position.  

![Figure 23](https://i.imgur.com/9ApDo68.png)  
_Figure 23_  

As with most other arrays, each key in the timeline maps to an item in the _Points_ array. Expanding an _Item_ reveals the controls for the camera's position:
- The `InVal` controls when the item happens on the timeline.
- The `OutVal` contains the `X, Y, and Z` positional values. `X` or `Y` control the position to the right or to the left, while the other controls how far or near the camera is; which is which depends on the point you're looking at the plane at, but using the `profile camera` command (more on that later) and looking at the value changes in-game will give you the answer. The `Z` value controls the vertical position of the camera.  
We'll discuss the `ArriveTangent`, `LeaveTangent`, and  `InterpMode` in the [Controlling Interpolation](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#controlling-interpolation) section, but these control how change between values happens.

2. **EulerTrack:** This track controls the camera's rotation.  

![Figure 24](https://i.imgur.com/knKY489.png)  
_Figure 24_  

- The `InVal` controls when the Item happens in the timeline.
- The `Outval` contains the `X, Y, and Z` rotational values. The `X` value is the rotation along the **Roll** axis, the `Y` value is the rotation along the **Pitch** axis, and the `Z` value is the rotation along the **Yaw** axis.  

![Figure 25](https://i.imgur.com/RAahi1T.png)  
_Figure 25_  

3. **LookupTrack:** This track adds the keys to the timeline.  

![Figure 26](https://i.imgur.com/nWGdESN.png)  
_Figure 26_  

- `Time` is where you set at what time to add the key.  
Without the keys in this track, you won't see any keys. For every key in the `PosTrack` or `EulerTrack` there must be a corresponding one here. Make sure the number of them and times match with each other.  

**Important note:** DO NOT, I repeat, DO NOT add a name in the `GroupName` property of an Item in the `LookupTrack`. This will impede the controls to take effect and you'll spend hours debugging why it isn't working. Totally not talking from experience...  

Make sure that if you add a new array key in the _InterpTrackMove_, that is, to either the _PosTrack, EulerTrack,_ or _LookupTrack,_ you also add a new key to the other ones, or else the game will crash. Also, remember that if you make a change of the `InVal` (the time) of any of these tracks, or you reorder its elements, you should do the same in the other tracks as well. The _FOV, DoF,_ and _InterpTrackDirector_ tracks are not subject to these observations.  

If you want to have your camera move or rotate from one point to another, simply add an item where you want your movement/rotation to start, and one where you want it to end, and set the appropriate values. The game will then move the camera from one position to the other one.  

**A small caveat about rotation:** If you're trying to set a small rotation from something like 355° to 5°, which should be a 10° turn, tweak it to be from -5° to 5°. A turn from 355° to 5° will actually translate to a 350° turn, which is probably not what you want.

## Getting Precise Camera Position and Rotation
When editing the _matinee camera's_ position and rotation, you could try setting it by trial and error, but there's a better way to get the position and rotation coordinates in-game that also allows you to see how your changes will look.

First of all, make sure you have tweaked your _Coalesced_ file to allow for mouse control during _conversation mode_, as explained in the [Setting Up the Coalesced for Camera Editing](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#setting-up-the-coalesced-for-camera-editing) section.  

With that set-up, go into the conversation you want to edit.  
You'd probably want to pause the conversation with `playersonly` when the camera you want to edit is active.  
With the game paused, type `toggleflycam` into the console, and then `profile camera`. Now the game is paused, you have control of the flycam, and you are able to see the camera's position and rotation in the HUD:

![Figure 27](https://i.imgur.com/qxV9XMq.jpg)  
_Figure 27_  

Surrounded by colored boxes, you have the following information:  
- **Rotation:** The rotation of the camera in **Y, Z, X** form. The first value is the **Y** value, the second the **Z**, and the third the **X**. These values are in unreal degrees, where _1_ degree equals _182.04_ unreal degrees, so it's easy to convert them back and forth. You can also use the **Hex Converter** tool, which has a built-in converter between degrees and unreal degrees.  
If when trying to find the rotation of a camera, you convert the unreal degrees to normal degrees and find that the values go outside the 360/-360 range, take that value, divide it by 360, and use the remainder as the value. This is the same as doing `yourVal modulo 360`. This happens sometimes when the rotation displayed in-game does not account for whether or not you've rotated the camera more than once and leads to crazy spinning, which in this case is not a good trick.  
- **Position**: The position of the camera in **X, Y, Z** form.  
- **FOV**: The current FOV. You can change the camera's FOV by typing `fov [0-n]` into the console. Sadly, this does not display the proper value when in flycam mode, so you need to write down which value you changed the FOV to.  
To reset the FOV to be controlled by the game, type `fov 0`.  

It may be the case that you'll get positional values from the flycam that are much higher than what's displayed by the _InterpTrackMove_, like in this case:  

![Figure 28](https://i.imgur.com/n8fYrK2.jpg)  
_Figure 28_

This happens because the _Interp_ (a sequence object to which the _InterpData_ is connected) has something as its **anchor**. So, the camera profiler displays the absolute values, that is, the anchor's position plus the local value set in the _InterpTrackMove_, while the _Interpreter_ only displays the local values.  
To figure out what the anchor is, from the **Dialogue Editor** click on the dialogue node and then on the marked icon:  

![Figure 29](https://i.imgur.com/O3lTK8K.jpg)  
_Figure 29_

This will open the **Sequence Editor** and display the appropriate _Interp_. (You could skip the previous step by opening the file in the **Sequence Editor**, but you then have to figure out which _Interp_ is the relevant one).  

![Figure 30](https://i.imgur.com/QZBsDsn.jpg)  
_Figure 30_

Now follow the line coming into the **Anchor** link to its source object, which in this case is the `ST_End001_Shuttle_Down_M` _BioStage_, then search for the object in the pcc file, get its position, and add/subtract it to the values displayed by the profiler. You could also just unlink the anchor and the _Interp_, but keep an eye out for unintended results.  

## Field of View
The Field of View controls how much area the camera is able to capture.  
Clicking on the _FOVAngle_ track reveals the following:  

![Figure 31](https://i.imgur.com/cidkcf2.jpg)  
_Figure 31_

1. **PropertyName:** This tells the game that this track controls the FOV. The name must be `FOVAngle` without typos, or it won't have any effect.
2. **TrackTitle:** The name displayed for the track, keep it to `FOVAngle` to keep things consistent.
3. **FloatTrack:** The property containing the array holding the items that control the FOV. Expanding this property you'll see the following:  

![Figure 32](https://i.imgur.com/g2S17Xo.jpg)  
_Figure 32_

1. **InVal:** The time at which the item takes place.
2. **OutVal:** The FOV value.
3. **InterpMode:** The interpolation mode for the item. We'll discuss them in the [Controlling Interpolation](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#controlling-interpolation) section.

Do note that the number of items in the _FOVAngle_ track don't necessarily need to match those in the _InterpTrackMove_, neither do they need to occur at the same time. You can have the same FOV through multiple cameras, or have multiple FOVs through the same camera.  

A low FOV value will result in less area being captured by the camera, while a high one will make the camera capture a bigger area.  

![Figure 33](https://i.imgur.com/IS9w5i0.png)  
_Figure 33_  

Without any change in the camera position, this gives the impression that it has made the camera be farther away from the subject, but if you check the position values or move the camera closer to the subject, you'll see that what has changed is, in fact, the area captured by the camera.  

![Figure 34](https://i.imgur.com/kr8ZbIq.png)  
_Figure 34_  

As you can see, an effect of a higher FOV value is that the elements closer to the camera seem to become thinner and stretched back, while a smaller FOV value makes the elements appear wider. This is an effect that you can use to your advantage depending on what you want to do, but usually, for face close-ups, a value between 23 to 33 FOV works the best.

To compare the FOV to real-life lenses, a high FOV value is similar to using a short lens, while a low FOV value is similar to using a long lens, minus the depth of field effects.  

# Other Topics
Here are topics that are beyond the basics that were covered before, but very important for camera modding.  

## Controlling Interpolation
When you have multiple keys in the _InterpTrackDirector_ or _BioEvtSysTrackDOF_ the game changes to them automatically, without transition, unless you manually set a transition time. However, for the _FOVAngle_ and _InterpTrackMove_ tracks, the game changes between them in a progressive linear fashion, but how this happens is something that can be controlled for each item in them through the `InterpMode` property. Pay attention to the fact that items in the _InterpTrackMove_ also have the `ArriveTangent` and `LeaveTangent` properties.

![Figure 35](https://i.imgur.com/eYIDP1g.png)  
_Figure 35_  

Items of the _PosTrack_ and _EulerTrack_ of the _InterpTrackMove_ track by default have their `InterpMode` set to either `CIM_CurveAutoClamped` or `CIM_Linear`, meaning they'll progressively change from one item to another in a linear fashion, while items of the _FloatTrack_ of the _FOVAngle_ track are set to `CIM_Constant`, meaning changes will occur only once the key is reached, and then remain until the next one.
 
The real power of these interpolation modes lies in the **Curve Editor**, where you can visualize and easily manually control how they interpolate.  
To access the **Curve Editor** click on it under the **Interpreter** tab.   

![Figure 36](https://i.imgur.com/84xBs0b.jpg)  
_Figure 36_  

The **x-axis** of this graph corresponds to the time, while the **y-axis** corresponds to the value of the keys. Numbered in _Figure 36_ we have:

1. **The Tracks' arrays:** Clicking on any of them will display in the graph the keys contained in that array.
2. **The Interpolation modes:** From here you can change between interpolation modes.
3. **The Keys:** These are the individual keys set by the track, with the added bonus of having handles that control the `arrive` and `leave tangents` of the key. Moving a key up/down in the viewer will increase/decrease its value while moving it right/left will change its placement on the timeline.  
4. **The Key's Value:** Here you can see and edit the actual value of the key.

The available interpolation modes are:  

![Figure 37](https://i.imgur.com/JKwyTEB.png)
_Figure 37_  

- **Constant:** Keep the value constant until it reaches the next key, at which moment it will instantly change the values.
- **Linear:** Makes the change between values be linear without any ease-in or ease-out.
- **Auto:** Makes the key's arrive and leave tangents smoother. Usually, `Auto/Clamped` works better.
- **Auto/Clamped:** Makes the key's arrive and leave tangents smoother.
- **User:** Allows for a custom-made curve. The mode will automatically switch to this whenever you manually tweak the handles of the key.
- **Break:** Allows you to control the arrive and leave tangents independently with the handles. Other modes have the tangents linked to each other.

Changes to a key's handles are reflected in the _ArriveTangent_ and _LeaveTangent_ properties of the Item (for _PosTrack_ and _EulerTracK_ ones) in the **Interpreter**, which gives you finer control over them. However, it's usually easier to modify them from the **Curve Editor**.

To change the interpolation mode of an item, select the appropriate one from the `InterpMode` property in the **Interpreter**, or click on the key and then on the mode in the **Curve Editor**. The selected interpolation mode will affect the part of the curve ahead of the key.

## Identifying Available Matinee Cameras
Before being able to add a new _matinee camera_, you need to know which camera actors are available to assume direct control of. The idea is to go through the pcc files that are loaded at the time of the conversation and look for the tags of `CameraActors` that are in them.  

The easiest way to know which cameras are available is to go check the _InterpDatas_ in the same dialogue and see if any uses a _matinee camera_, then write down the name of the camera actor. Take into account that the group name and the camera actor names may sometimes not be the same.  

![Figure 38](https://i.imgur.com/NkaV4SV.jpg)  
_Figure 38_  

If there are no _matinee cameras_ in the conversation, or you need to use an extra one, to know which files are loaded you can use the **Streaming Levels HUD** ASI mod, which you can install via the **ASI Manager** tool.

![Figure 39](https://i.imgur.com/MhU6Hf9.jpg)  
_Figure 39_  
_You can toggle this HUD by pressing `Ctrl + T`._  

Camera actors are usually located in the more general files. If your conversation is in `BioD_CitHub_WardsFluxP3_LOC_INT.pcc`, chances are that the cameras will be in either `BioD_CitHub.pcc` or `BioD_CitHubWardsFlux.pcc`.  

![Figure 40](https://i.imgur.com/bojkHCb.png)  
_Figure 40_  

Now, an even easier way once you get the hang of it (although not as easy as the first method) is using the **LiveLevelEditor (LLE)** tool. I won't go into much detail since this is not a guide about it, but the following should get you to what you need:  

![Figure 41](https://i.imgur.com/gjWDg8d.png)  
_Figure 41_  

1. Open the **LLE** before starting the game. You may be asked to install extra files if it's the first time you use it.
2. Open the game and load the conversation.
3. Go back to the **LLE** and click on "Initialize Editor". It will take a couple of seconds for any change to happen, but if it doesn't work repeat **steps 1** to **3**.
4. Click on "Regenerate Actors List", which will make the tool display the list of loaded files. This may take a couple of seconds to work, but if it doesn't, click "Cancel" and repeat this step.
5. Click on a file on the left, then on the right a list of actors contained in that file and active in-game will be displayed.
6. Look through them for any `CameraActor_n`, or check through other files.
7. With a camera found, right-click on it, and then click on "Open in Package Editor".
8. Now you just need to write down the name tag. Remember to check the index value too.  

And there you have it, now you know how to figure out which camera actors are available to use as a _matinee camera_. All you have left is to test it in-game.  
If you load into a different level while the **LLE** is open, you'll need to repeat **steps 3** through **8**.

## Adding a New Matinee Camera
Technically, "adding" is the wrong term to use here, since what we'll do is just add the _InterpGroup_ and _InterpTracks_ to control a camera actor, but let's roll with "adding".  

To add the controls for a matinee camera, follow these steps:

1. Open the _InterpData_ you want to add the controls to in the **InterpViewer**.
2. On the top left, click on "Add InterpGroup".
3. A prompt will be launched asking you for a name for the _InterpGroup_. Input the name you want to give it, best practice being that of the camera actor, and click "Ok". If the name has an index, write it without the index and then tweak the `GroupName` property for the index.  

![Figure 42](https://i.imgur.com/6yIWIWT.jpg)  
_Figure 42_  

4. With the _InterpGroup_ selected, click on "Add Property" from the _Interpreter_ toolbar.
5. In the new window select the `m_nmSFXFindActor` property, and then click "Add Property".  

![Figure 43](https://i.imgur.com/4OIVT2Q.jpg)  
_Figure 43_  

6. Change the added property to be the camera actor you want to target.  

![Figure 44](https://i.imgur.com/tJ5foha.jpg)  
_Figure 44_  

7. Right-click on the newly created camera _InterpGroup_, select "Add New InterpTrack".
8. Search for "InterpTrackMove" in the window that will pop up, and then click "Add". Don't confuse it with "BioInterpTrackMove".  

![Figure 45](https://i.imgur.com/kdFC9GZ.png)  
_Figure 45_  

9. Repeat **steps 7** through **8**, but this time select "InterpTrackFloatProp".  

![Figure 46](https://i.imgur.com/sbASs8D.jpg)  
_Figure 46_  

10. Select the newly added _InterpTrackFloatProp_ track, and add the `PropertyName` property from the "InterpTrackFloatProp" class.

![Figure 47](https://i.imgur.com/LXSxsCt.jpg)  
_Figure 47_  

11. Set that property to "FOVAngle". Make sure it is exactly that, or else the game won't recognize the track.  
12. Add the `TrackTitle` property from the "InterpTrack" class and set it to "FOVAngle".  

![Figure 48](https://i.imgur.com/WSu7W9r.jpg)  
_Figure 48_  

If you've done everything correctly the result will look like this:

![Figure 49](https://i.imgur.com/BODMMg4.png)  
_Figure 49_  

The _InterpTrackFloatProp_ track will change its name to "FOVAngle" after you save the file.

## Adding the InterpGroupDirector
If your _InterpData_ does not have an _InterpGroupDirector_, follow these steps to add it:

1. Open the _InterpData_ you want to add the director to in the **InterpViewer**.
2. On the top left, click on the "Add InterpGroupDirector".  

![Figure 50](https://i.imgur.com/ThJUzHx.jpg)  
_Figure 50_  

3. Right-click on the newly created _InterpGroupDirector interpgroup_, then click on "Add New InterpTrack".
4. From the pop-up window select the "InterpTrackDirector" track, then click "Add".

![Figure 51](https://i.imgur.com/QXG5pkx.png)  
_Figure 51_  

5. Repeat **steps 3** and **4*, but this time add the "BioEvtSysTrackDOF" track.  

![Figure 52](https://i.imgur.com/SKePSW0.jpg)  
_Figure 52_  

And there you go, it's that easy! The end result should look like this:  

![Figure 53](https://i.imgur.com/xviSyGT.jpg)  
_Figure 53_  

## Adding the Conversation InterpGroup
If your _InterpData_ does not have a _Conversation InterpGroup_, follow these steps. If you just want to add the track that controls the _switch cameras_, jump to **step 4**.

1. Open the _InterpData_ you want to add the director to in the **InterpViewer**.
2. On the top left, click on "Add InterpGroup".
3. A prompt will be launched asking you for a name for the _InterpGroup_. Input "Conversation" as the name.   
4. Right-click the newly created _Conversation InterpGroup_, select "Add New InterpTrack".  
5. Search for "BioEvtSysTrackSwitchCamera" in the window that will pop up, and then click "Add".  

![Figure 54](https://i.imgur.com/uQcgylP.png)  
_Figure 54_  

The result will look like this:  

![Figure 55](https://i.imgur.com/CUVOyDT.jpg)  
_Figure 55_

## Controlling Dialogue Wheel Cameras
You've set your beautiful _matinee camera_ shots, used the right _switch cameras_, and created a nice flow and pacing of the shots. However, as soon as your conversation hits a dialogue wheel everything goes down the drain with an ugly camera angle. How can you fix this? This is the question we'll be answering in this section.  

The basic gist of how dialogue wheels work is that, for example, you have **Dialogue Node A (DNA)**, which plays **_InterpData A_**. This **DNA** then has 3 branches that branch into other dialogue nodes. The game will set a dialogue wheel right after the end of _InterpData A_ and will be in this state until you select a dialogue choice, in which case it will proceed to play the _InterpData_ associated with your dialogue choice.  
While it's waiting for you to choose, the game will automatically select an available _switch camera_ that it thinks will work the best.  
Here's a visual explanation viewed in the **Dialogue Editor**:  

![Figure 56](https://i.imgur.com/LDlDXeO.jpg)  
_Figure 56_

To control the camera that plays during the dialogue wheel limbo there are two options:
- Use _switch cameras_, which is the simplest method, but again, you're limited by the preset cameras.
- Use a _matinee camera_, which is a bit more involved, but gives you the most control.

### Dialogue Wheel with Switch Camera
This method is very simple: Go to **_InterpData A_**, add a _switch camera_ right at the end of it, and then set its `bUseForNextCamera` property to true.  

![Figure 57](https://i.imgur.com/1sFoc6y.jpg)  
_Figure 57_

This tells the game to use that camera for whatever it does next, which in our case is the dialogue wheel. Setting the `bUseForNextCamera` to true also makes it so the game ignores that key for the _InterpData_ it's inside of. So if you placed it a bit before the ending of it or earlier, the game will not switch to it. However, setting it at the end makes it easier to know what it's for just by looking at the timeline.  

If you want to use a custom angle though, or for some reason this method is not taking effect (which happens sometimes for some reason, and the solution is to create a whole new _InterpData_), you can use a _matinee camera_ for the dialogue wheel.

### Dialogue Wheel with Matinee Camera
Since this method is a bit more involved, let's put hands to work and the explanation of what exactly it is doing will come a bit later.  

1. From the **Dialogue Editor** open in the **Sequence Editor** the dialogue node that triggers the wheel or just open the file directly in the **Sequence Editor** and look for the appropriate _Interp_.  
2. From the **Sequence Object Toolbox** add 2 `SeqAct_Interp` and 2 `InterpData` objects _(double click on them in the toolbox)_.  

![Figure 58](https://i.imgur.com/fY9JX1q.jpg)  
_Figure 58_  

3. Connect the created `InterpData` objects into the `Data` **Variable Links** of the `Interps`.
4. Click on one of the `Interps`, then on _Interpreter_ add a new array element to the `VariableLinks` array.
5. Go to the newly added array element, and set its `LinkDesc` to the name of the _matinee camera_ you're gonna use.  

![Figure 59](https://i.imgur.com/enrRVNr.png)  
_Figure 59_  

6. In the same `Interp`, add the `bClientSideOnly, bLooping,` and `bRewindOnPlay` properties from the `SeqAct_Interp` class.  

![Figure 60](https://i.imgur.com/hzLapFX.png)  
_Figure 60_  

7. Set the newly added properties to true.

![Figure 61](https://i.imgur.com/yIOwUMy.jpg)  
_Figure 61_  

- OPTIONAL:  Remove the `OutputLinks` property to get a neater look since we won't need it.

8. Repeat **steps 4** to **7** for the other `Interp`.
9. Add the `InterpLength` property from the `InterpData` class to both _InterpDatas_, and then set said properties to how long you want them to last. They will loop and restart after the end.  

![Figure 61.5](https://i.imgur.com/Uj4S0vW.png)  
_Figure 61.5_  

10. Add to both `Interps` a `m_aObjComment` property from the `SequenceObject` class, and add a new array element to the property of both afterward.
11. Set the comment of one of the `Interps` to something like "WheelDirector", and set the other one to "WheelCam" or something more distinctive, if you plan to use different cameras for different wheels. This is merely for visual purposes.  

![Figure 62](https://i.imgur.com/1w0zoIQ.png)  
_Figure 62_  

12. Right-click the _InterpData_ linked to the "WheelDirector" and select "Open in InterpViewer".
13. Inside the _InterpData_ add an `InterpGroupDirector` with its respective tracks.
14. Add a new _Camera InterpGroup_, using the same camera name as in **step 5**. DO NOT add any track to it. This group will be empty.
15. Add a key in the _InterpTrackDirector_ to target the _Camera InterpGroup` you created. You can also add and set the DOF.  

![Figure 63](https://i.imgur.com/TBPIQfe.jpg)  
_Figure 63_

16. Right-click on the _InterData_ linked to the "WheelCam" and open it with the **InterpViewer**.
17. Add a new _Camera InterpGroup_, using the same camera name as in **steps 5** and **14**. This time do add all its required _InterpTracks_ and properties.  

![Figure 64](https://i.imgur.com/jd3GyB8.jpg)  

18. Set any of the position and rotation values you want, but make sure that if you add movement, said movement ends in the same position it began, or else the camera is gonna jump since this movement will be looping.  

Alright, we're almost done and so far so good. Why we've placed the _InterpGroupDirector_ and the camera _InterpGroup_ in separate places will come at the end.  

Before we proceed to the next steps, allow me to explain what the sequence for a conversation _Interp_ is:  

![Figure 65](https://i.imgur.com/LTvKzvP.png)  
_Figure 65_  

When a dialogue node in the conversation (as seen in the **Dialogue Editor**) is reached, it triggers the `BioSeqEvt_ConvNode` that references it in the sequence, this is marked by "Start" in _Figure 65_. This in turn triggers the `Play` input of an _Interp_, which starts playing whatever is in its related _InterpData_. Then, when the _InterpData_ ends, the _BioSeqAct_EndCurrentConvNode_ is triggered, marked by "End" in _Figure 65_, which ends the dialogue node so the game can proceed to the next thing, which in our case is the dialogue wheel.  

What we are going to do to tell the game to use our _matinee camera_ for the wheel is to start playing the _Interps_ we set before right after the _InterpData_ that triggers the wheel ends, and then stop them whenever a branch starts:

19. Select the `EndCurrentConvNode` of the _Interp_ that triggers the branches (not the one from the branches themselves), and add the `OutputLinks` property from the `SequenceOp` class.  

![Figure 66](https://i.imgur.com/2qVNin0.jpg)  
_Figure 66_  

20. Add a new array element to the `OutputLinks` property, and connect it to the "Play" input of both the "WheelDirector" and "WheelCam1".  

![Figure 67](https://i.imgur.com/Ee77i9q.jpg)  
_Figure 67_

21. Now you need to look for the _Interps_ that correspond to each of the branches that occur from the dialogue wheel, and then connect the output of their _ConvNode_ to the "Stop" input of both the "WheelDirector" and "WheelCam1". While on the following image I placed them close to each other for visual purposes, most of the time they will be far from each other, so you'll have to play a bit with the zoom.

![Figure 68](https://i.imgur.com/urHkL3T.jpg)  
_Figure 68_  

And that's it! Now your dialogue wheel will use your _matinee camera_. This does look like quite a lot of steps, but once you get the hang of it it's not too difficult.  

Going back to answering why the _InterpGroupDirector_ and the actual camera _InterpGroup_ are in separate _InterpDatas_, it is so that if later you want to have a different camera angle for another wheel, you can create a new _InterpData_ as in **steps 4-8** and **17**, while reusing the same director _InterpData_.  
The director is always targeting the same camera group, in our example `Cam1`, but the actual values of that camera are in a "remote" _InterpData_. So which values get used just depends on which camera _InterpData_ you trigger in **step 20**, as long as it has the camera group name.  
Basically, you get a universal director, and multiple separate "remote" cameras you can trigger at will.  

Remember, you need to start them by with the end of the branching _Interp_, and you need to stop them with each start of the different branches.

## Dealing with Camera Clipping
You are casually going through your conversation and then you get scared the heck out of by this:  

![Figure 69](https://i.imgur.com/X1NFzX1.jpg)  
_Figure 69_  

This happens because of the `NearPlane` property of _switch cameras_. As explained in the section related to them, they have a radius that erodes/clips what's inside in order to clear any obstacles, which is the `NearPlane` value. Usually, it is either low or 0, which means little to no clipping, but sometimes it is higher, which leads to the problem in question.  
This can happen with a _matinee camera_ during the dialogue wheel, or during a _switch camera_ at any point.

### Clipping During Matinee Cameras
If clipping happens during a _matinee camera_ at the dialogue wheel, the solution is to go to the _InterpData_ that triggers the dialogue wheel and add a _switch camera_ that has a low `NearPlane` to it, with the `bUseForNextCamera` property set to true.  
You can go to the [Choosing a Switch Camera](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#choosing-a-switch-camera) section to learn how to know the `NearPlane` values of the cameras.  

You don't need to switch to the _Conversation_ group in the _InterpGroupDirector_, this will not change your camera but will take care of the clipping.  

### Clipping During Switch Cameras
If the clipping happens during a normal _InterpData_ or the dialogue wheel, and the camera you have set is a _switch camera_, the solution is to:

1. Add a _SFXInterpTrackSetPlayerNearClipPlane_ track into the _Conversation InterpGroup_.
2. Add an element to the `m_aNearClipKeyData` array. Its `m_fValue` default value will be 0, which is what we want in order to override the _switch camera's_ `NearPlane` property. Don't forget to also add an array element to the `m_aTrackKeys` array.  

![Figure 70](https://i.imgur.com/Muktp3Y.jpg)  
_Figure 70_  

## Adding a BioStage
If you've found out that your conversation lacks a _BioStage_, follow these steps to add one:

1. First you gotta figure out which stage to use, so open the **Asset Database**. You may need to generate a new database if this is your first time using the tool.
2. Go to the "Meshes" tab, and look into the meshes that begin with "ST_", these are the _BioStages_. Make sure to toggle on `Wireframe` and `Toggle Mesh Rendering`.
3. Once you've found a _BioStage_ you think will work, right-click any of the files listed on the "Usages" column on the right, and select "Open Usage".  This will open the pcc file that contains the _BioStage_ in the **Package Editor**.  

![Figure 71](https://i.imgur.com/stX3pj6.jpg)  
_Figure 71_  

4. In the opened filed, look for the _BioStage_ object inside `TheWorld.PersistentLevel`.
5. Open the pcc file that contains the `StartConversation` object that triggers the dialogue in the **Package Editor*, and go to its `PersistentLevel`.  

![Figure 72](https://i.imgur.com/mwdASBq.png)  
_Figure 72_  

6. Drag and drop the _BioStage_ object from the "donor" file into the `PersistenLevel` of the file you want to add it to.
7. In the "Package porting options" window that will pop up, click "Clone All References (Experimental)".  

![Figure 73](https://i.imgur.com/CBY4hac.jpg)  
_Figure 73_  

If everything went well, your file should look something like this (remember the export number of the _BioStage_ object):  

![Figure 74](https://i.imgur.com/j0vLqjK.jpg)  
_Figure 74_  

8. Open the file's sequence in the **Sequence Editor**, and look for the `StartConversation` object that triggers the dialogue.
9. From the "Sequence Object Toolbox" add a `SeqVar_Object`.
10. Add an `ObjValue` property to it from the `SeqVar_Object` class.
11. Set the value of this property to the export number of the added _BioStage_ object.
12. Connect the `SeqVar_Object` to the `Stage` link of the `StartConversation` object.
13. Make sure that the `Player` and your other actors are connected to nodes. If you need more nodes or want to change the name of one so it matches the ones in the _BioStage_ (you'll probably figure this after trial and error), go to the `VarLinks` property of the `StartConversation` object.  

![Figure 75](https://i.imgur.com/MExw9PY.jpg)  
_Figure 75_  

At this point, we've added the _BioStage_ to the file and added it to the sequence so it gets used by the conversation. We still need to place it in the correct location, and make sure it doesn't clash with any _Blocking Volumes_.  

14. Open the game, go where the conversation takes place, then type `showlocation` into the console. This will display the player coordinates, which is where we'll place the _BioStage_, so write down the coordinates. If you can't physically go to where you'll place the _BioStage_, use the flycam with `profile camera` and use the camera position values.  

![Figure 76](https://i.imgur.com/skDZWVy.jpg)  
_Figure 76_  

15. Go back to the newly added _BioStage_ object in the **Package Editor**, and change the values inside its `Location` property to match the coordinates you got. If it doesn't have a `Rotation` you may want to add it to change its orientation if needs be. Note that this time the rotation values are inputted in normal degrees.  

![Figure 77](https://i.imgur.com/NAIwMu4.jpg)  
_Figure 77_  

16. Load the conversation and make any necessary adjustments to the _BioStage's_ location and rotation. You may also try placing the actors in different nodes, as mentioned in **step 13**.

Many times this will be the end of the story. Things should be in place and working. However, it may be the case that you find your actors stepping over other meshes or having weird clashes with objects and stuff. The solution for this is to disable their collisions or blocking volumes, which is discussed in the next section.  

### Disabling Blocking Volumes
The steps to identify the involved meshes/volumes and disable them is as follow: 
1. Go right beside the mesh/are that's causing trouble, then type `profile pawn self` into the console. This will display information related to the player pawn, but most importantly, what you are standing on. If it says anything besides "BlockingVolume..." you can ignore it, but if it is a _blocking volume_ write down its name. 

![Figure 78](https://i.imgur.com/0tEX4Ne.jpg)  
_Figure 78_  

2. Finding which file contains the _blocking volume_ takes a little bit of patience. They are usually located under `TheWorld.PersistentLevel` in `BioA` files that refer to the place where the conversation takes place, and are kinda similar to the dialogue file name. For example, our conversation happens in `BioD_End001_481HubQuarians.pcc` in the command room, and `BlockingVolume_0` happens to be inside `BioA_End001_460Command.pcc`.
3. With your target found, add a `UniqueTag` property from the `Actor` class to ALL the _blocking volumes_ present in the file, EXCEPT the one you found in **step 1**, then give them unique names.  You'll be asked if you want to add the new names, click "Yes".

![Figure 80](https://i.imgur.com/eVAxoxm.png)  
_Figure 80_  

4. Go to the sequence that triggers the _StartConversation_ of your dialogue.
5. Add 2 `SeqAct_Toggle` objects (from the "Actions" tab), and a `BioSeqVar_ObjectFindByTag` object (from the "Variables" tab).
6. Connect the `ObjectFindByTag` object (same number as unique tags) to one the `Toggles`.
7. Add the `m_bSearchUniqueTag` and `m_sObjectTagToFind` properties from the `BioSeqVar_ObjectFindByTag` class to the `ObjectFindByTag` object. Set the `m_bSearchUniqueTag` property to true.
8. Clone the `ObjectFindByTag` objects to have one per _blocking volume_ to disable.
9. Set the `m_sObjectTagToFind` properties to the unique tags you added to the _blocking volumes_. You'll be asked if you want to add the new names, click "Yes". 
10. Clone each of all the `ObjectFindByTag` objects once, resulting in having two sets.
11. Connect one set to one of the `Toggles` and the other set to the other one.

![Figure 81](https://i.imgur.com/e5bugBI.jpg)  
_Figure 81_  

Right now what we've done is prepare 2 toggles that are going to disable and then reenable all the _blocking volumes_ we need.  

12. Connect the `Out` link of the `StartConversation` object to the `Turn on` input of one of the toggles. 

![Figure 82](https://i.imgur.com/oO4JUeL.jpg)  
_Figure 82_  

In the next steps, we're gonna reroute whatever objects trigger the conversation.  

13. Break the `Output` links of all the nodes that hit the `Play` input of the `StartConversation` object.  

![Figure 83](https://i.imgur.com/qJUQ3ev.jpg)  
_Figure 83_  

14. Link the `Ouput` links of the nodes you just modified to the `Turn off` input of the free toggle.  

![Figure 84](https://i.imgur.com/7nXJzlf.jpg)  
_Figure 84_  

15. Finally, link the `Out` link of the toggle to the `Play` input link of the `StartConversation` object.

![Figure 85](https://i.imgur.com/S5HpPz4.png)  
_Figure 85_  

You can now test if you had success with the `toggledebugcamera` command during the conversation, and then trying to go through the areas. If it goes right through them it means you had success.  
The reason we are disabling almost all the _blocking volumes_ is because aside from trial and error, we have no reliable way to know which _blocking volumes_ are the ones that do the trick, so we just do disable almost all of them.
Sometimes the problematic volumes may be in a different file than what you thought, so you may need to repeat some of the steps. With patience, blood, and tears, this is doable and worth it.

**Small note:** Using the debug camera makes it so that you'll need to close and open the game again before being able to load a file, otherwise, the game will crash.  

## Creating Linear Camera Motion Across Multiple InterpDatas
During your camera modding journey you may come across a situation where you'll want a linear camera movement to span multiple _InterpDatas_. There are two solutions to have it be precise and smooth.

### Linear Camera Motion with Dedicated Tool
One method is to use the **Mass Effect Camera Motion Calculator** tool. It is a small external tool I built that asks you for information regarding what you want to do, and then calculates and tells you where and what values to set.  
You can download it from the GitHub repo: [https://github.com/Exkywor/MECamMotionCalc/releases](https://github.com/Exkywor/MECamMotionCalc/releases).  

After downloading it, double-click _MECamCalc.exe_ and a terminal window will launch. There you'll be prompted to input the required information to calculate the values.  
This is what a normal example usage will look like:

```
How many InterpDatas does the camera movement span? 4
InterpData 1 length in seconds: 5 
At what time in InterpData 1 does the movement begin? 3.75
InterpData 2 length in seconds: 4.16 
InterpData 3 length in seconds: 2.1 
InterpData 4 length in seconds: 7.212 
At what time in InterpData 4 does the movement end? 4.4
Starting position as comma separated values (x,y,z): -2391.71, -51000.11, 1431.7
Starting rotation as comma separated values (x,y,z): 0, 19.1693, -117.4392
Ending position as comma separated values (x,y,z): -2408.41, -51032.3, 1444.4
Ending rotation as comma separated values (x,y,z): 0, 25.35, -113.74
For how many time points do you want to calculate values? 3
In which InterpData (1 to n) does time point 1 happen? 1
At what time of it does time point 1 happen? 5
In which InterpData (1 to n) does time point 2 happen? 3
At what time of it does time point 2 happen? 0.75
In which InterpData (1 to n) does time point 3 happen? 4
At what time of it does time point 3 happen? 0
```
After this, the results will be:

```
STARTING POINT
InterpData 1, at time 3.75
----------------------------
Position: -2391.71 -51000.11 1431.70
Rotation: 0.00 19.17 -117.44

TIME POINT 1:
InterpData 1, at time 5.00
----------------------------
Position: -2393.46 -51003.49 1433.03
Rotation: 0.00 19.82 -117.05

TIME POINT 2:
InterpData 3, at time 0.75
----------------------------
Position: -2400.35 -51016.76 1438.27
Rotation: 0.00 22.37 -115.53

TIME POINT 3:
InterpData 4, at time 0.00
----------------------------
Position: -2402.24 -51020.41 1439.71
Rotation: 0.00 23.07 -115.11

ENDING POINT
InterpData 4, at time 4.40
----------------------------
Position: -2408.41 -51032.30 1444.40
Rotation: 0.00 25.35 -113.74

Press Enter to exit the program
```  

Then it is just a matter of adding the resulting values in the indicated places.  

**Important note:** As of version 1.0.2, I haven't built input validation into it. However, there should be no issues as long as you input numerical values when prompted.  

### Linear Camera Motion with Remote Camera
The other method is doing something similar to the technique used in the [Dialogue Wheel with Matinee Camera](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Camera-Modding,-From-Noob-to-Not-So-Noob#dialogue-wheel-with-matinee-camera) section, so we'll assume you're familiar with it.

First, create empty camera groups in all the _InterpDatas_ the motion will span, and then target them with their _InterpTrackDirectors_.  

![Figure 86](https://i.imgur.com/oaZMtDE.jpg)  
_Figure 86_  

Then, open the sequence containing the _InterpData_, and add a new _SeqAct_Interp_ and _InterpData_ objects. Add the appropriate properties, minus `bLooping`. The `InterpLength` should that of the sum of the lengths of all the _InterpDatas_ you want the movement to span.  

![Figure 87](https://i.imgur.com/q8dTRLF.jpg)  
_Figure 87_  

Open the newly created _InterpData_, add a new camera group with the same name as the one you're targeting inside your normal _InterpDatas_, and then add the appropriate tracks and the motion you want it to do.  

![Figure 88](https://i.imgur.com/oZX84Fb.jpg)  
_Figure 88_  

The last thing to do is to connect the `ConvNode` of the first _Interp_ of the motion to the `Play` input of the remote camera _Interp_, and the `Completed` and `Reversed` outputs of the last _Interp_ of the motion to the `Stop` input of the remote camera _Interp_. This sets the remote camera to start playing at the first _Interp_, continue playing, and only stop once you reach the end of the last _Interp_ that you want the motion to span.  

![Figure 89](https://i.imgur.com/QTvZLFI.jpg)  
_Figure 89_  

## Alternate Method for Targeting Matinee Cameras
When learning how to control cameras, the way we did it was by creating an _InterpGroup_ with some `GroupName` property, usually that of the _matinee camera_ actor, and then targeting the camera via the `m_nmSFXFindActor` property.  

![Figure 90](https://i.imgur.com/mBc9hYB.jpg)  
_Figure 90_  

However, there is an alternate method that does not involve the find actor property but requires a bit of sequence editing. The steps are as follow:  

1. Open the _Interp_ corresponding to your _InterpData_ in the **Sequence Editor**.
2. Add a new `VariableLink` with the same name as the `GroupName` property, if it's not there already.
3. Add a `BioSeqVar_ObjectFindByTag` object.
4. Add a `m_sObjectTagToFind` property to the object, and make it target the tag of your _matinee camera_.
5. Connect the object to the VarLink.  

![Figure 91](https://i.imgur.com/t1ToG5U.jpg)  
_Figure 91_  

Here's the relationship between properties:  

![Figure 92](https://i.imgur.com/ycxyncO.png)  
_Figure 92_  

In simple terms, we have an _InterpGroup_ named something containing the camera controls. Then there's an "input" in the _Interp_, matching that _InterpGroup_. And finally, we add an object to be affected by that group.  

Now, given that this process takes a couple more steps than a simple property, the question arises of why would one want to follow this method. The answer to that would that in Mass Effect 3 there's no real need to target cameras this way. However, in Mass Effect 2 this is THE way to do it. In ME2 there is no `m_nmSFXFindActor` property for _InterpGroups_, so all actors (which include _matinee cameras_) are controlled this way. Besides that, since this technique applies to all actors, you can combine it with some sequence editing to get some pretty flexible options regarding which actor is targeted by some controls.

## EXPERIMENTAL: BioStage Editing
When talking about _BioStages_ and _switch cameras_ I mentioned that they cannot be edited. This is not 100% true. The truth is that _BioStages_ cannot be directly edited with the **LegendaryExplorer** tools, and you can only control _switch cameras_' rotation, FOV, and a bit of their DOF, but not without the risk of having unforeseen effects somewhere else if the files are still in memory.  

However, after running some experiments, I've found out that it is possible to edit a _BioStage_ to move around its nodes and cameras, and also later refine the camera position. All of this without causing issues, in theory, to other scenes. A big caveat though: This requires more testing, so I can't say it will work 100% of the time, but in theory, it should.  

### Making It Unique
The first thing we'll need to do is clone, rename, and relink the _BioStage_ so that no other part of the game gets theoretically affected by our changes.  

1. Clone (the clone tree option) the _BioStage_ object inside `PersistenLevel`.
2. Set its `tag` property to a unique name.
3. Clone (the clone tree option) the _BioStage_ and _SkeletalMesh_.
4. In the "Metadata" tab, set their names to something unique. Then set their indexes to 0, including the two `Components` inside the _BioStage_.

![Figure 93](https://i.imgur.com/cktGnSb.jpg)  
_Figure 93_  

5. Go to the _BioStage_ object inside `PersistentLevel`, and in the "Metadata" tab set its `Archetype` to be the _BioStage_.
6. Repeat the same process for the `CylinderComponent` and `SkeletalMeshComponent` inside the _BioStage_.

![Figure 94](https://i.imgur.com/rWPHIgg.jpg)   
![Figure 94](https://i.imgur.com/xIMaA3M.jpg)  
![Figure 94](https://i.imgur.com/bOpLGVJ.jpg)  
_Figure 94_  

7. Go to the `BioWorldInfo` and add an array element pointing to the _BioStage_ in its `ClientDestroyedActorContent` property.

![Figure 95](https://i.imgur.com/x1pR5LM.jpg)  
_Figure 95_  

8. Go to the `SkeletalMeshComponent` inside the _BioStage_ and set its `SkeletalMesh` property to your cloned `SkeletalMesh`.  

![Figure 96](https://i.imgur.com/WECJUCM.jpg)  
_Figure 96_ 

With that done, we can tweak the _BioStage_ without the risk of it affecting other things.

### Moving Nodes and Switch Cameras
We're gonna get the _BioStage_ out of the game and into a 3D editing program, in this case, Blender, then edit the mesh and bring it back into the game.

If you plan to use Blender, you'll need the following scripts:
- [PSK import](https://github.com/Befzz/blender3d_import_psk_psa)  
Install as a normal Blender addon.
- [Fixed fbx export script](https://drive.google.com/file/d/1t6K2_M7vizbX6OhwaaUrLXfyw5_miQgN/view)
Manually place into `Blender x.xx\x.xx\scripts\addons\io_scene_fbx`.  

To convert an fbx file to upk to bring back into the game, you'll need these too:
- [FBX Converter 2013.3](https://www.autodesk.com/developer-network/platform-technologies/fbx-converter-archives)
- [February 2015 Unreal Development Kit](https://www.indiedb.com/engines/unreal-development-kit/downloads/february-2015-unreal-development-kit-udk)

With that done, find the PCC file containing your _BioStage_ and open it in **Mesh Explorer**. Then right-click the _BioStage_ mesh and select "Export Mesh to PSK with UModel".  

![Figure 97](https://i.imgur.com/dNElHe5.jpg)  
_Figure 97_

Open Blender, press `N` to open the sidebar, then in the "PSK/PSA" tab click "Import PSK" and select the mesh you exported.  

![Figure 98](https://i.imgur.com/DF8cqvO.jpg)  
_Figure 98_  

You'll see the _BioStage_ mesh and its skeleton. The skeleton is all the little lines you see, which are the bones. Each bone is used by the game as either a node or a _switch camera_.  

With the skeleton selected, press `Tab` to go into "Edit Mode", where you'll be able to select individual bones and see their names.  

![Figure 99](https://i.imgur.com/NNRfgcJ.jpg)  
_Figure 99_  

Now you can inspect which bones correspond to what to move them around and place the nodes and cameras wherever you want.  
My suggestion is to move them with their axis constrained. That is, with a bone selected, press `g` to start moving it or `r` to start rotating it, and immediately after press `x/y/z` to constrain the movement to that axis.  
Given that when importing meshes into packages the mesh cannot have more bones, we cannot add new nodes or cameras, but just being able to move them to custom positions should be more than enough.  

After you're done with your changes, go to `File > Export > FBX` and export your file, making sure to disable the "Add Leaf Bones" option under "Armature".  

![Figure 100](https://i.imgur.com/aH57RO9.jpg)  
_Figure 100_  

To get the fbx into upk, which is the format **Meshplorer** requires, open the **FBX Converter**, add your fbx file, and click convert. Open the **UDK Editor**, and import the converted fbx into the "Content Browser".  Then right-click the package and hit "Save".  

![Figure 101](https://i.imgur.com/jvdgNMs.png)  
_Figure 101_  

Now go back to **Mesh Explorer**, right-click the _BioStage_ mesh, and select "Replace MEsh from UDK".  
If you get a message saying that the rotation has changed, open the mesh in the **Package Editor**, go to the "Binary Interpreter" tab, then click on `Rotation Origin`. This will show you the relevant hex code part, set all the highlighted code to zeros. Then hit "Save Hex Changes".  

![Figure 102](https://i.imgur.com/056FAbI.jpg)  
_Figure 102_  

And we're done with the main bulk of editing a _BioStage_! Now go in-game and see the result of your changes.

### Refining the Switch Cameras
The last step is setting the proper rotation, FOV, and DOF values for the _switch cameras_ you moved around. Simply go to the _BioStage_, find the Camera item in the `m_aCameraList` array, and tweak the values to what you need.  

![Figure 103](https://i.imgur.com/3CaJ3qa.jpg)  
_Figure 103_  

Here's a before and after of a tweaked _switch camera_ and a node moved around (where Raan stands):  

![Figure 104](https://i.imgur.com/9ODR13M.png)
_Figure 104_

# Miscellaneous  
Here are some topics that are useful for the camera modding process, but are definitely tangential.

## Setting up the Coalesced for Camera Editing  
By default, the game lacks certain QoL features for camera modding, like moving the flycam up or down or controlling its view with the mouse. We'll add the needed functionality via editing the _BioInput_ of the _Coalesced_ file, and then I'll suggest some keybindings I also find useful to add.  

If you've never edited the _Coalesced_ files, you can do so with the **Coalesced Editor** tool from ME3Explorer. The basic process is as follows:  

1. Launch the tool.
2. Next to "Source", click "Browse", and navigate to and select your game's **Coalesced.bin**. It should be under `[GAME INSTALL FOLDER]\BIOGame\CookedPCConsole\Coalesced.bin`
3. Click on "Convert".
4. Go to the folder where the Coalesced was converted, if you didn't change anything it should be `[GAME INSTALL FOLDER]\BIOGame\CookedPCConsole\Coalesced`, and open the _BioInput.xml_ file.  
5. **HERE'S WHERE YOU ADD THE THINGS WE'LL SEE IN A BIT.**
6. Save the file.
7. Go back to the **Coalesced Editor**, click "Browse" next to Source again and navigate to and select _Coalesced.xml_. It's inside the same folder as _BioInput.xml_.
8. For "Destination", choose the path where the original `Coalesced.bin` was. `[GAME INSTALL FOLDER]\BIOGame\CookedPCConsole\`.
9. Click "Convert".

You can leave the coalesced folder that was created, or you can delete it if you want. DO NOT delete the _Coalesced.bin_ file that you just created.  

The basic QoL lines we're gonna add in **step 5** are these:

- In `<Section name="sfxgame.sfxgamemodeconversation">` paste the following:  
```
<Value type="2">( Name="A", Command="PC_StrafeLeft" )</Value>
<Value type="2">( Name="D", Command="PC_StrafeRight" )</Value>
<Value type="2">( Name="W", Command="PC_MoveForward" )</Value>
<Value type="2">( Name="S", Command="PC_MoveBackward" )</Value>
<Value type="2">( Name="MouseX", Command="PC_LookX" )</Value>
<Value type="2">( Name="MouseY", Command="PC_LookY" )</Value>
<Value type="2">( Name="E", Command="MoveDown" )</Value>
<Value type="2">( Name="Q", Command="MoveUp" )</Value>
```

- In `<Section name="sfxgame.sfxgamemodebase">` paste the following:
```
<Value type="2">( Name="MoveUp", Command="Axis aUp Speed=0.75" )</Value>
<Value type="2">( Name="MoveDown", Command="Axis aUp Speed=-0.75" )</Value>
```

- In `<Section name="sfxgame.sfxgamemodeflycam">` paste the following:
```
<Value type="2">( Name="Q", Command="MoveDown" )</Value>
<Value type="2">( Name="E", Command="MoveUp" )</Value>
```

In the end, it should look like this:  

![Figure 105](https://i.imgur.com/i96g9Oy.png)  
_Figure 105_  

What we've set up allows you to move the camera freely with the flycam during a conversation, and move it up and down with the E and Q keys.

I also like to add the following key bindings for my most used commands in `<Section name="sfxgame.sfxgamemodebase">`:  
```
<Value type="2">( Name="p", Command="playersonly", Control=True )</Value>
<Value type="2">( Name="o", Command="toggleflycam", Control=True )</Value>
<Value type="2">( Name="o", Command="toggledebugcamera", Alt=True )</Value>
<Value type="2">( Name="i", Command="profile conversation", Control=True )</Value>
<Value type="2">( Name="i", Command="profile camera", Alt=True )</Value>
<Value type="2">( Name="i", Command="profile none", Shift=True )</Value>
<Value type="2">( Name="l", Command="showlocation", Control=True )</Value>
<Value type="2">( Name="NumPadZero", Command="fov 0" )</Value>
<Value type="2">( Name="NumPadOne", Command="fov 23" )</Value>
<Value type="2">( Name="NumPadTwo", Command="fov 33" )</Value>
<Value type="2">( Name="NumPadThree", Command="fov 40" )</Value>
<Value type="2">( Name="NumPadFour", Command="fov 60" )</Value>
<Value type="2">( Name="NumPadFive", Command="fov 15" )</Value>
<Value type="2">( Name="NumPadSix", Command="fov 35" )</Value>
<Value type="2">( Name="NumPadSeven", Command="fov 45" )</Value>
<Value type="2">( Name="NumPadEight", Command="fov 80" )</Value>
<Value type="2">( Name="NumPadNine", Command="fov 100" )</Value>
<Value type="2">( Name="One",Command="slomo 0.1", Control=True )</Value>
<Value type="2">( Name="Two",Command="slomo 0.2", Control=True )</Value>
<Value type="2">( Name="Three",Command="slomo 0.3", Control=True )</Value>
<Value type="2">( Name="Four",Command="slomo 0.4", Control=True )</Value>
<Value type="2">( Name="Five",Command="slomo 0.5", Control=True )</Value>
<Value type="2">( Name="Six",Command="slomo 0.6", Control=True )</Value>
<Value type="2">( Name="Seven",Command="slomo 0.7", Control=True )</Value>
<Value type="2">( Name="Eight",Command="slomo 0.8", Control=True )</Value>
<Value type="2">( Name="Nine",Command="slomo 0.9", Control=True )</Value>
<Value type="2">( Name="Zero",Command="slomo 0", Control=True )</Value>
<Value type="2">( Name="One",Command="slomo 1", Alt=True )</Value>
<Value type="2">( Name="Two",Command="slomo 2", Alt=True )</Value>
<Value type="2">( Name="Three",Command="slomo 3", Alt=True )</Value>
<Value type="2">( Name="Four",Command="slomo 4", Alt=True )</Value>
<Value type="2">( Name="Five",Command="slomo 5", Alt=True )</Value>
<Value type="2">( Name="Six",Command="slomo 6", Alt=True )</Value>
<Value type="2">( Name="Seven",Command="slomo 7", Alt=True )</Value>
<Value type="2">( Name="Eight",Command="slomo 8", Alt=True )</Value>
<Value type="2">( Name="Nine",Command="slomo 9", Alt=True )</Value>
<Value type="2">( Name="Zero",Command="slomo 10", Alt=True )</Value>
```

## Editing While the Game is Running
Camera modding is a process that requires a lot of trial and error. If you had to close and reopen the game every time you did an edit, that would be horrible, but thanks to the amazing developers of these tools, that's not the case!  

All you need to do is install the `AutoTOC ASI v2` ASI mod through the **ASI Manager*. Then, as long as you are directly editing **PCC files** inside the game installation folder, you can save the files and you'll see the changes after you load a save.    

![Figure 106](https://i.imgur.com/rjEFkJR.jpg)  
_Figure 106_  

## Loading a Save While in a Conversation
There will be moments where you are editing only the start of a conversation, but it is a long one and maybe also leads to a long cutscene, so stopping midway to reload is not possible and it takes so long. What do you do? Simple! Open the in-game console and input `open biop_nor`. This will load you right away into the Normandy. From there you can just reload your save to continue editing. This paired with the previous advice will make your modding life way more efficient and painless.

# Related Guides
These are some guides that you'll probably be interested in for conversation and camera modding:
- [Overview of the Dialogue Editor](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Overview-of-the-Dialogue-Editor)
- [Introduction to Plot Management](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Introduction-to-Plot-Management)
- [Mass Effect 3: Redirecting, Replacing and Adding Audio to Conversations](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3:-Redirecting,-Replacing-and-Adding-Audio-to-Conversations)
- [Creating Custom FaceFX using FaceFX Editor](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Creating-Custom-FaceFX-using-FaceFX-Editor)

# Final Words
Before ending this, I want to give special thanks to Lunk/Lunkensko/Linkenski for teaching me pretty much all I know about camera modding. All this knowledge I've shared is just what I've been able to learn from him through what have probably been too many questions. I'm extremely thankful for his help and patience in getting me this far.  

Camera editing is a process that can be frustrating and requires a lot of patience at times, but the results are worth it. My only hope is that this guide helps you accomplish whatever vision you've set for your mod.  
Happy modding!  