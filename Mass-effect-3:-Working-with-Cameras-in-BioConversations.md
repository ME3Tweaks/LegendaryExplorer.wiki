## **WORK IN PROGRESS**

The goal of this guide is to help you understand how cameras in BioConversations work in Mass Effect 3, how to control them, add new ones, and create motion between them so you can modify the camera work behind conversations in the game.

In Mass Effect 3, cameras operate in two types of situations: Animcutscenes and BioConversations. Animcutscenes are, as the name implies, cinematic situations, done in-game, where the player has no control or interaction, these are a pain to edit and are not covered by this guide. BioConversations, on the other hand, are cinematic situations where conversations happen, and these you'll be able to modify following this guide.

Before you can get hands to work, you need to find the .pcc file where your conversation is, and then in which InterpData you'll be operating. For more information on this, refer to the end of this guide.
Alright, having found the conversation you want to edit, let's get this started!

* Tweaking an Existing Camera
The first thing you need to do is identify which camera you want to edit.
You can quickly do this by:
1. Expanding the InterpGroupDirector
2. Clicking on the InterpTrackDirector track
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