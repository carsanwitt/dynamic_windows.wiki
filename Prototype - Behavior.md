![Final Prototype](http://uppix.net/f/9/b/3d55584ced355c5a0a6c4eee0876f.jpg)

The code for running the final prototype can be found under `src/milestone_3_final_prototype/` along with a readme explaining how to use it. I will not review the code in depth in here are is it relatively short and rather self explanatory.

For a technical description of the prototype, have a look at [this page](https://github.com/sinlab-semester-2012/dynamic_windows/wiki/Prototype:-Technical-Description).

# Three occlusion modes.

The program will track up to a number of people at a time, but it will only react to the one closer to the prototype. There are three different kinds of behaviors which can be toggled between using the keys 1, 2 and 3.

[This video](https://vimeo.com/57558181) illustrates the three different modes at work.

### Mode #1: Align with subject's line of sight.

This is the original and most basic mode. The program computes the angle of the subject to the prototype plane at the location of each servo, and orients each blind in that direction, effectively letting the subject see through the prototype.

### Mode #2: Face the subject

Using the angle computed at the previous step, the program simply shifts the value by 90° through a modulus operation. This way each blind faces the subject, always directing its own reflection to him/her. This also creates a very nice effect when crossing in front of the blinds as they'll do a 180° turn before continuing facing you on the other side. Although an intentional effect, this is also because of the technical limitation that is the limited range the servo can turn at.

### Mode #3: Chaotic controlled behavior

In this mode, I tried to create an unpredictable and intense reaction from the prototype, seemingly chaotic. In fact, it's a simple linear conversion from the precomputed angle of the person to the servo.
During initialization, each blind is assigned a random integer in the range 3:19. This number represents the rotation speed (it multiplies the normal angle). Each blind also has a corresponding port number (0,2,4,6,8,10) which we use in combination with the random number to create an initial shift in angle. The formula is `(tmp_angle * rnd + rnd * (port+1)) % PI`. As you can see, a modulus operation was also used, which creates once more the flipping effect seen in Mode 2, but at unexpected moments.