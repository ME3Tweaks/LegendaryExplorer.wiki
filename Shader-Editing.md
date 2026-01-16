# Shader Editing for Legendary Edition
Shaders are the code that runs on the GPU to draw the different faces of a polygon. They are used to modify the look of items based on the camera angle, lighting, reflectivity, material type, and other properties that compose the look of a graphic on the screen.


## Tools you'll need
 - Legendary Explorer Nightly
 - [RenderDoc](https://renderdoc.org/)
    - DirectX11 Shader Decompiler Plugin for RenderDoc
 - Windows SDK [via Visual Studio Optional Components](https://visualstudio.microsoft.com/downloads/) or [Standalone](https://learn.microsoft.com/en-us/windows/apps/windows-sdk/downloads)

## Running RenderDoc to modify a shader
RenderDoc is an advanced tool that can capture the execution of of a frame being drawn to the screen (or multiple frames, if configured). This drawing process includes the various stages of shader pipelines, a process that is previewable in RenderDoc.

To begin editing a shader, you must start the game process via RenderDoc, meaning you must launch the game via a DRM-free executable, as it must be able to hook graphics APIs before boot. You can configure the launch path via the `Launch Application` tab.

<img width="1101" height="249" alt="image" src="https://github.com/user-attachments/assets/5e9a15c3-7ac2-4c54-986f-7521c4c224fa" />

Once configured, you can launch the game via RenderDoc's launch button. The game will then launch.

In order to edit a shader, you must have the shader on-screen and drawing that frame as part of the graphics pipeline. You can then use the keyboard commands listed in the top left of the game window, or via RenderDoc's user interface.

<img width="768" height="257" alt="image" src="https://github.com/user-attachments/assets/7accb921-0475-404d-8fdb-c4e601af8763" />

Once your frame has been captured, you can close the game, as shader preview is done in RenderDoc, not in game. After your capture, your window should look something like this: 
<img width="2256" height="1331" alt="image" src="https://github.com/user-attachments/assets/36a3a842-aa58-40fd-b4e6-7cde50e172fd" />

RenderDoc benefits greatly from having a large screen, or multiple displays. For the sake of this guide, neither of these will be true, but feel free to configure the tab layout as you need. We will have the event browser on the left, the Texture Viewer on the bottom right, and the rest of the tabs in their original positions.

<img width="2256" height="1331" alt="image" src="https://github.com/user-attachments/assets/8f02af4d-1876-4dd3-b9f5-2c8b6c478aed" />

On the left side of the window, in the Event Browser, you can see each step of the frame generation. If you highlight the first item and hold the down arrow, the texture preview will progressively become closer to the final frame. In the Texture Viewer you will see something akin to this (Mass Effect 1 title screen as an example) - where different parts of the image are being composed together. In the below picture, you can see the inputs and outputs tab to the frame - the inputs may be the textures you see in Package Editor.

<img width="1108" height="374" alt="image" src="https://github.com/user-attachments/assets/4094915d-c58b-46e9-89ad-ab2b77981fe8" />

** To be continued... **


