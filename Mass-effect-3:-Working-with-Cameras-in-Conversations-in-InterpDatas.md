## **WORK IN PROGRESS**

The goal of this guide is to help you understand how cameras in InterpDatas work in Mass Effect 3, how to control them, add new ones, and create motion between them so you can modify the camera work behind conversations in the game.

In Mass Effect 3, cameras operate in two types of situations: _Animcutscenes_ and _BioConversations_.  
_Animcutscenes_ are cinematic situations, done in-game, where the player has no control or interaction. These are not covered by this guide.  
_BioConversations_, on the other hand, are cinematic situations where conversations happen. These can be ambient conversations, where no camera work happens, or have a _BioStage_ that allows, among other things, for cameras to be set up and manipulated. Now, these _BioStages_ can have automatic cameras set up that are triggered when a conversation piece has no _InterpData_ associated with it, or the one it had finished playing. _BioStages_ can also have cameras that operate inside _InterpData_ blocks, these give you greater control over how things look and are the ones we're gonna be discussing in this guide.

We're gonna continue under the assumption that you've found a suitable conversation piece. If you want to learn how to identify where a conversation's cameras you want to edit is located, and how to know if this guide is applicable to it, please refer to the end of this guide.
With all that said, let's get started!

### The Key Elements
Once you have your InterpData object opened in the InterpViewer, you'll be able to see the two important InterpGroups for camera work: The camera group, and the InterpGroupDirector.  

![Figure 1](https://i.imgur.com/rL4q7JU.png)

Expanding the camera group will display the following:

![Figure 2](https://i.imgur.com/8dMgXp8.png)
1. The camera InterpGroup container. Contains the position and fov tracks.
2. The InterpTrackMove track. This is where the position and rotation of a camera is set.
3. The FOVAngle track. This track controls the FOV (Field of View) of the camera, and can have different keys having different values at different times.
4. A key. These determine when a specific set of values happen. Multiple keys allow you to have change of values over time, creating movement.
5. The track's properties. This area is context depending, you'll be able to modify and add/remove different properties depending on the track you have selected.

Expanding the InterpGroupDirector will display the following:


### Tweaking an Existing Camera
The first thing you need to do is identify which camera you want to edit.
You can quickly do this with the following steps:
<ADD STEP TO OPEN THE INTERPDATA IN THE INTERPVIEWER>
1. Expand the InterpGroupDirector. With it expanded you can see when 
2. Click on the InterpTrackDirector track.
3. On the lower center, expand the CutTrack property.
4. 
3. Checking the array elements inside the CutTrack array

* _Rotation_
* _Position_
* _FOV_
* How Cameras are Controlled?
* Adding and Switching to a New Camera
* Motion Between Cameras

**Advanced Tricks**
- Finding your PCC
- Finding your InterpData