## Work Day #1

`Date:` Jan. 11, 2021 - Virtual

`Time:` **6:15 pm - 7 pm**

**Goals:**
* Get reacquainted with software 

**What I Did:**
* Reviewed MATLAB programs

## Work Day #2

`Date:` Jan. 21, 2021 - Virtual

`Time:` **3 pm - 4 pm**

**Goals:**
* Get reacquainted with software 

**What I Did:**
* Reviewed MATLAB programs

**My Next Tasks:**
* Figure out what's wrong with plug

## Work Day #3

`Date:` Feb 24th, 2021 - Virtual

`Time:` **8 am - 11:30 am**

**Goals:**
* Get input from VR controllers

**What I Did:**
* Tried to implement VR controllers in DotCloudVRPracticeFOV.m
* Added some code that deal with hand tracking but they did not work
* Ended up looking into KbCheck to see if I can switch the keyboard input to the controllers via deviceIndex

**My Next Tasks:**
* Research into KbCheck (and similar functions) to figure out how to get input from external devices 

## Work Day #4

`Date:` April 8th, 2021 - Virtual

`Time:` **2:30 pm - 4 pm**

**Notes:**
* "As this driver does not actually support special VR controllers, only a minimally
useful ‘input’ state is returned for compatibility with other drivers, which is
based on emulating or faking input from real controllers, so this function will be
of limited use. Specifically, only the input.Valid, input.Time and input.Buttons fields are
returned, all other fields are missing. input.Buttons maps defined OVR.Button_XXX
fields to similar or corresponding buttons on the regular keyboard." - http://psychtoolbox.org/docs/PsychOpenHMDVR
* ^^ Since psychtoolbox does not support special VR controllers, here are some alternatives
    * Create cloud of dots in Unity & use the VR controllers for pointers & buttons
    * Use keyboard for input & answering questions while using VR headset for the display
    * Look into http://psychtoolbox.org/docs/PsychGPUControl

**Unity Steps:**
* Download Unity & Setup VR
* Get Hand Motions/Input
* Create Question Screen
* Create Cloud of Dots

**Psychtoolbox Steps:**
* Create Cloud of Dots/Immersive
* Create Question Screen
* Get Keyboard Input

**By end of semester:**
* Create cloud of dots in Unity & use the VR controllers for pointers & buttons
* Use keyboard for input & answering questions while using VR headset for the display
* Clean up code
* Put code in Github
* Documentation

**Update**
* Dr. Pratte said not to work on Unity stuff and just get input from the keyboard.

## Work Day #5

`Date:` April 29th, 2021 - Virtual

`Time:` **9 am - 1 pm**

**What I did:**
* Clean up code into final script
* Clean Up Git
* Add documentation