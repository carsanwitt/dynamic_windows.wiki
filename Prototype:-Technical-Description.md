![Final Prototype](http://uppix.net/f/9/b/3d55584ced355c5a0a6c4eee0876f.jpg)

The code for running the final prototype can be found under `src/milestone_3_final_prototype/` along with a readme explaining how to use it. I will not review the code in depth in here are is it relatively short and rather self explanatory.

For a description of the behavior of the prototype (it's usage), have a look at [this page](https://github.com/sinlab-semester-2012/dynamic_windows/wiki/Prototype:-Behavior).

## Components Disposition

The general component disposition is show below. The Kinect and Servo Controller are not attached to the prototype itself, unlike the servos which are screwed into the wood.

![prototype components](http://uppix.net/d/4/5/0f19a7636adea014e29da391703d3.png)

## Servo Controller Wiring

The diagram below shows the wiring of the USB controller, witch servos connected on even-numbered ports (it was easier to connect them this way.)

![wiring of controller](http://uppix.net/9/2/1/09a14930397701db742e59900a488.png)

## Servo Controller Configuration

The [Pololu Mini Maestro USB Controller](http://www.pololu.com/catalog/product/1356) can be figured using the driver software available on Pololu's website (Pololu Maestro Control Center). Under serial settings, "USB Dual Port" must be selected.

After Installing the mirrored blinds with the servos on their default neutral position, measurements were made in order to determine the right minimum and maximum values for each servo corresponding to the desired working range of [0,180]°. The experimental values are visible below.

![servo ranges](http://uppix.net/7/f/4/959a357547e367446d994eff879de.jpg)

From these I was able to configure the controller as shown below. Notice the approximations made by the software, specially for the 8-bit values, which are the ones used by the protocol used to send commands to the servos.

![software values](http://uppix.net/1/2/e/736708dcd955d40044ff2114289d9.png)

## Command Protocol

Once the servos have been configured as described above, we can control them from the serial interface as described in the user's guide, using [a variety of protocols](http://www.pololu.com/docs/0J40/5.c).

I chose to use the Mini SSC Protocol for simplicity. In order to send commands this way, one must simply map angles in the range [0;180] to values between 0 and 255. Mini SSC commands are described under the previous link, and simply consist of byte values corresponding to, in order: `0xFF, servo_port_number, servo_target_8-bit_value`. The code below illustrates this procedure:

![controlling the servos from processing](http://uppix.net/b/7/b/3235260762b727ec12c23985ce050.png)