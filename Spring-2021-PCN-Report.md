Once you open MATLAB, you should be in the VR_Practice folder (there is also a shortcut to this folder on the desktop). Here, you will find all of the code/demos I messed with. In EndProductSpring2021.m (C:\ptbMatlab\VR_Practice\EndProductSpring2021.m), I mostly derived the code from DrawDots3DDemo. I used the teapot demo and stripped it so that there was no more teapot and the particles that were coming out of the spout were white. This allowed for the observation of 3D dots in space with continuous head tracking, zoom in/out function into and out of the cloud of dots, no borders (infinite space), and all in stereoscopic mode.

In this script, you can choose to have the particles rotate around an axis and view the cloud of dots in motion, or you can keep the cloud of dots stable and not moving to better view each dot (I commented where to fix the code if you would like to see the different views - lines 408-414). The cloud of dots is organized in a conelike/beamlike shape so that you can view denser amount of dots vs spread out dots.

Pressing the ESCape key ends the demo. Holding down the left click button on the mouse while moving the mouse in the demo will zoom in/out. Simply moving the mouse without pressing anything will move the cloud up/down/left/right.

When viewing the experiment in the VR headset, you can use the mouse to interact with the cloud of dots. You can zoom in and out of the cloud. When you zoom in and go within the cloud, you can view the dots all around you, and they get bigger/smaller and look 3D. I think this achieves an immersive feel. However, when you get close to a dot by moving your head or moving the mouse to zoom closer, the dot starts to separate within the eyes, just like when you move your finger too close between your eyes.

This is a final draft (cleaner & more organized script) of the work I did this year. In DotCloudinVRPracticeFOV.m, this is a messier version with all the things I tried to implement like the hand tracking feature (by mapping the keyboard strokes to the VR controllers), but this driver does not support controller capability yet. I also messed with the lighting, movement, and keyboard input.

Future:
* Controller capability
    * Instead of the mouse, be able to use the VR controllers to move point in space & select direction of overall dots
* Individual dots moving in their own directions rather than all together
* Implement in experiment
