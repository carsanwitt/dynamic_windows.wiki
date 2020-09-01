![Final Prototype](https://raw.githubusercontent.com/wiki/carsanwitt/dynamic_windows/images/proto.png)

The code for running the final prototype can be found under `src/milestone_3_final_prototype/` along with a readme explaining how to use it. I will not review the code in depth in here are is it relatively short and rather self explanatory.

For a description of the behavior of the prototype (it's usage), have a look at [[Prototype - Behavior]].

## Components Disposition

The general component disposition is show below. The Kinect and Servo Controller are not attached to the prototype itself, unlike the servos which are screwed into the wood.

![prototype components](https://raw.githubusercontent.com/wiki/carsanwitt/dynamic_windows/images/placement.png)

## Servo Controller Wiring

The diagram below shows the wiring of the USB controller, witch servos connected on even-numbered ports (it was easier to connect them this way.)

![wiring of controller](https://raw.githubusercontent.com/wiki/carsanwitt/dynamic_windows/images/wiring.png)

## Servo Controller Configuration

The [Pololu Mini Maestro USB Controller](http://www.pololu.com/catalog/product/1356) can be figured using the driver software available on Pololu's website (Pololu Maestro Control Center). Under serial settings, "USB Dual Port" must be selected.

After Installing the mirrored blinds with the servos on their default neutral position, measurements were made in order to determine the right minimum and maximum values for each servo corresponding to the desired working range of [ 0, 180 ]°. The experimental values are visible below.

![servo ranges](https://raw.githubusercontent.com/wiki/carsanwitt/dynamic_windows/images/ranges.jpg)

From these I was able to configure the controller as shown below. Notice the approximations made by the software, specially for the 8-bit values, which are the ones used by the protocol used to send commands to the servos.

![software values](https://raw.githubusercontent.com/wiki/carsanwitt/dynamic_windows/images/maestrosettings.png)

## Command Protocol

Once the servos have been configured as described above, we can control them from the serial interface as described in the user's guide, using [a variety of protocols](http://www.pololu.com/docs/0J40/5.c).

I chose to use the Mini SSC Protocol for simplicity. In order to send commands this way, one must simply map angles in the range [0;180] to values between 0 and 255. Mini SSC commands are described under the previous link, and simply consist of byte values corresponding to, in order: `0xFF, servo_port_number, servo_target_8-bit_value`. The code below illustrates this procedure:

![controlling the servos from processing](https://raw.githubusercontent.com/wiki/carsanwitt/dynamic_windows/images/codefororient.png)