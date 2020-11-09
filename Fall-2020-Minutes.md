## Work Day #1

`Date:` Aug. 31, 2020 - Magruder Hall

`Time:` **9:20 am - 10:30 am**

**Goals:**
* Get reacquainted with software 

**What I Did:**
* Cable management
* Reviewed MATLAB programs
* Started up the Oculus Rift to make sure everything still works fine

**My Next Tasks:**
* Figure out where to go from here
* Upload code to Github

## Lab Meeting #1

`Date:` Aug. 31, 2020 - Webex

`Time:` **3:00 pm - 4:10 pm**

**Semester Goals:**
* Create 3D cloud where the user can point towards the direction of the dots
* Create 3 separate cloud of dots that go in separate directions

## Work Day #2

`Date:` Oct. 6th, 2020 - Virtual

`Time:` **5 pm - 7 pm **

**What I Did:**
* Upload code to Github
* Figure out which code works & what to work with

**What needs to be worked on:**
* HMDPractice.m
* VRDotSpiralCloud
* VRDrawDots3D

**My Next Tasks:**
* Fix broken code
* Make the cloud of dots show on the headset
* Figure out how to use VR controllers in psychtoolbox

## Work Day #3

`Date:` Oct. 12th, 2020 - Virtual

`Time:` **10:45 am - 1:30 pm**

**What I Did:**
* Review Code
* Extracted the dots portion from the teapot demo (VRHMDDemo1.m) and combined it with the DrawDots3DDemo.m to make the DotCloudinVRPractice.m file to mess with floating dots

**My Next Tasks:**
* Fix broken code (HMDPractice.m, VRDotSpiralCloud, VRDrawDots3D)
* Fix "Field of View" so that the cloud of dots are more immersive
* Figure out how to use VR controllers in psychtoolbox

## Work Day #4

`Date:` Nov. 9th, 2020 - Virtual

`Time:` **9 am - 12:45 pm**

**What I Did:**
* Mess with DotCloudinVRPractice.m to try to improve the field of view and put this in DotCloudinVRPracticeFOV.m
* Had to search up the difference between modelview matrix and projection matrix to change the field of view so that its 3D

**My Next Tasks:**
* Figure out lighting
* Figure out how to adjust distance of cloud to headset based on position of person so that they can get closer to the dots
* Put random dots all around the person
* Figure out how to use VR controllers in psychtoolbox
   * Instead of updating the global position (x,y,z) by mouse movement, use VR controls
   * Be able to read hand position to do things like get a response (look into handStatus, localHandPoseMatrix, globalHandPoseMatrix, handTrackingSupported)
* Fix broken code (HMDPractice.m, VRDotSpiralCloud, VRDrawDots3D)
