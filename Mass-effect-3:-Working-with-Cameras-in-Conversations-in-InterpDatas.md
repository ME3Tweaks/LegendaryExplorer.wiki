## **WORK IN PROGRESS**

The goal of this guide is to help you understand how cameras in InterpDatas work in Mass Effect 3, how to control them, add new ones, and create motion between them so you can modify the camera work behind conversations in the game.

In Mass Effect 3, cameras operate in two types of situations: _Animcutscenes_ and _BioConversations_.  
_Animcutscenes_ are cinematic situations, done in-game, where the player has no control or interaction. These are not covered by this guide.  
_BioConversations_, on the other hand, are cinematic situations where conversations happen. These can be ambient conversations, where no camera work happens, or have a _BioStage_ that allows, among other things, for cameras to be set up and manipulated. Now, these _BioStages_ can have automatic cameras set up that are triggered when a conversation piece has no _InterpData_ associated with it, or the one it had finished playing. _BioStages_ can also have cameras that operate inside _InterpData_ blocks, these give you greater control over how things look and are the ones we're gonna be discussing in this guide.

We're gonna continue under the assumption that you've found a suitable conversation piece. If you want to learn how to identify where a conversation's cameras you want to edit is located, and how to know if this guide is applicable to it, please refer to the end of this guide.
With all that said, let's get started!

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