## **WORK IN PROGRESS**

The goal of this guide is to help you understand how cameras in InterpDatas work in Mass Effect 3, how to control them, add new ones, and create motion between them so you can modify the camera work behind conversations in the game.

In Mass Effect 3, cameras operate in two types of situations: _Animcutscenes_ and _BioConversations_.  
_Animcutscenes_ are cinematic situations, done in-game, where the player has no control or interaction. These are not covered by this guide.  
_BioConversations_, on the other hand, are cinematic situations where conversations happen. These can be ambient conversations, where no camera work happens, or have a _BioStage_ that allows, among other things, for cameras to be set up and manipulated. Now, these _BioStages_ can have automatic cameras set up that are triggered when a conversation piece has no _InterpData_ associated with it, or the one it had finished playing. _BioStages_ can also have cameras that operate inside _InterpData_ blocks, these give you greater control over how things look and are the ones we're gonna be discussing in this guide.

We're gonna continue under the assumption that you've found a suitable conversation piece. If you want to learn how to identify where a conversation's cameras you want to edit is located, and how to know if this guide is applicable to it, please refer to the end of this guide.
With all that said, let's get started!

### The Key Elements
Once you have your InterpData object opened in the InterpViewer, you'll be able to see the two important InterpGroups for camera work: The _Camera_ group, and the _InterpGroupDirector_.  

![Figure 1](https://i.imgur.com/rL4q7JU.png)  
Figure 1

Expanding the camera group will display the following:

![Figure 2](https://i.imgur.com/8dMgXp8.png)  
Figure 2
1. The camera InterpGroup container. Contains the position and fov tracks.
2. The InterpTrackMove track. This is where the position and rotation of a camera is set.
3. The FOVAngle track. This track controls the FOV (Field of View) of the camera, and can have different keys having different values at different times.
4. The keys in the track. These determine when a specific set of values happen. Multiple keys allow you to have change of values over time, creating movement.
5. The Interpreter. This area is context depending, you'll be able to modify and add/remove different properties depending on the track you have selected.

Expanding the InterpGroupDirector will display the following:

![Figure 3](https://i.imgur.com/ecJY2IR.png)  
Figure 3
1. The InterpTrackDirector track. This is where you control which camera is active at different moments.
2. The BioEvtSysTrackDOF track. Here is where the DOF (Depth of Field) is set. You can change it through the timeline with the different keys.
3. The keys in the track, similar to the camera ones.
4. The InterpTrackEvent. This, along with other tracks, are tracks that may or may not be present in your InterpData. They allow for more specific effects like fades, rumbles, and others.

### Tweaking an Existing Camera
Now that you know the main elements, we can proceed to identify the camera you want to edit.
You can quickly do this with the following steps:
1. Expand the InterpGroupDirector.
2. Click on the InterpTrackDirector track.
3. On the Interpreter area (Figure 2, 5), expand the CutTrack property.
4. Identify the Item that corresponds to the camera key in the timeline.
![Figure 4](https://i.imgur.com/UgqFNKh.png)  
Figure 4  
_Each item in the CutTrack array maps to a key in the timeline, where the first key in the timeline is the first item of the array, and the last key in the timeline is the last item of the array._
5. Expand the desired item, which will display, among other things, which camera is active at that key.
![Figure 5](https://i.imgur.com/g4n2k71.png)  
Figure 5  

* _Rotation_
* _Position_
* _FOV_
* How Cameras are Controlled?
* Adding and Switching to a New Camera
* Motion Between Cameras

**Advanced Tricks**
- Finding your PCC
- Finding your InterpData