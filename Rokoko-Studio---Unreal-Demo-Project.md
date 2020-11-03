<h2 align="center"> Rokoko Studio - Unreal Demo Project</h1>

[Rokoko Studio](https://www.rokoko.com/en/products/studio) is a powerful and intuitive software for recording, visualizing and exporting motion capture.

This Demo project let's you start up a scene with a character already set up for Rokoko Studio live streaming for you to test out and learn how the Rokoko Studio Live works. 

---

## Requirements
- Unreal Engine 4.25.4
- Rokoko Studio 1.18.0b

## Featured in this demo project
- A charecter set up for body, finger and face data streaming from Rokoko Studio
- Virtual camera setup
- Props ready to add to your tracker inside Rokoko Studio

---

This demo project for Unreal contains a more advanced setup with [HTC Vive integration](https://www.rokoko.com/en/products/virtual-production) 
and Virtual Camera use and streaming using the [Rokoko Remote App](https://apps.apple.com/us/app/rokoko-remote/id1465692290). 

The project comes with dependencies for the plugins "Rokoko Studio Live", "SteamVR" and "VirtualCamera".

![](https://github.com/Rokoko/Unreal-Demo-Project/raw/Rasmus-patch-1/Images/unrealViewport.PNG?raw=true)

If you want to learn more about the basics of setting up your own character for streaming from Rokoko Studio to Unreal Engine, you can watch this tutorial: https://www.youtube.com/watch?v=ibawBo0d4gk (replace with new video)

Or take a look at the **Rokoko Studio Live Plugin for Unreal Engine documentation**: https://github.com/Rokoko/rokoko-studio-live-unreal-engine/wiki/Rokoko-Studio-Live-Plugin-for-Unreal-Engine


## Getting Started for Streaming

The demo project has our mime character already set up for streaming from Rokoko Studio. You will only need to insert your Rokoko actor name from Studio into the animation blueprint and hit "apply".

![](https://github.com/Rokoko/Unreal-Demo-Project/blob/Rasmus-patch-1/Images/AnimBP.PNG?raw=true) 

![](https://github.com/Rokoko/Unreal-Demo-Project/blob/Rasmus-patch-1/Images/RokokoActorName.PNG?raw=true) ![](https://github.com/Rokoko/Unreal-Demo-Project/blob/Rasmus-patch-1/Images/RokokoActorNameStudio.PNG?raw=true)

Then enable Unreal streaming from Rokoko Studio and hit play in the Unreal editor. 

![](https://github.com/Rokoko/Unreal-Demo-Project/blob/Rasmus-patch-1/Images/LiveStream.PNG?raw=true) ![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/raw/rasmusRokoko-patch-1/Images/UnrealPannel.gif)

Rokoko Studio is now streaming live to Unreal Engine. 

## Virtual Camera Setup

In Studio, connect to steamVR and add trackers. Assign one of these trackers to any prop. Now the tracker data is being streamed to Unreal via Live Link

If you want to use the virtual camera, you have to change the gamemode to VirtualCameraGamemode (or SiggraphVirtualCameraGameMode). In order to control what prop from Studio is currently controlling the tracker, open up the VirtualCameraPlayerController (or SiggraphVirtualCameraGameMode) in your content browser. In here, you can change the class defaults "Input source" to "Live Link", and state a Live Link Target Name (You can see the valid targets inside the Live Link window while playing). 

For siggraph we used a custom virtual camera, that has some gamepad controls for controlling the scene. If you want to check these controls out, they are defined in the input manager under project settings. 
If using the siggraphCamera, you also need to open up the level blueprint, and reconnect BeginPlay to the loose nodes (They tell the siggraphcamera where to find certain actors). The siggraph version of the virtual camera does not work in packaged builds. 

If you want Box-1 from Studio to control the virtual camera, you have to change the target name to prop:L:Box-1 for example

## Issues

File a bug in [GitHub Issues](https://github.com/RokokoElectronics/rokoko-studio-unreal-sample-project/issues)

## License

Copyright (c) Rokoko Electronics ApS. All rights reserved.

Licensed under the [GNU GPLv3](https://github.com/RokokoElectronics/rokoko-studio-unreal-sample-project/blob/master/LICENSE.md) License.
