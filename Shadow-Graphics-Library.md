## What is it?
A software reimplementation of a subset of the OpenGL 1.2 API.

## Why does it exist?
To prove to myself I can read the OpenGL spec fully understand it and if need be, implement it. Project started in 2004 and has only occasionally been tinkered with since.

## Dependencies 
For convenience I have started using some of my other libraries:
* [SCFObjectExtensions](https://github.com/rjadroncik/Shadow-Common-Files/tree/master/Source/ObjectExtensions) - Used to work with texture memory, though the library itself contains a lot more functionality.
* [SCFMathematics](https://github.com/rjadroncik/Shadow-Common-Files/tree/master/Source/Mathematics) - Used for vector and 3D math.
* [SCFImaging](https://github.com/rjadroncik/Shadow-Common-Files/tree/master/Source/Imaging) - Used to load images in the test app. 
* [SCFTimer](https://github.com/rjadroncik/Shadow-Common-Files/tree/master/Source/Timer) - Used to work with high precision timers to simulate in-game passage of time. 

## Test app
I have made a simple test app allowing me to test out the various features.

![](https://raw.githubusercontent.com/rjadroncik/Shadow-Graphics-Library/master/ShadowGraphicsLibrary.png)