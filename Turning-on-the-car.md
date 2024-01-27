## The power board
The car has a power board which allows you to turn on and off the main electronics of the car as well as select between using a battery as a power source or using a DC jack. **Do not connect both at the same time, choose**

## Connecting the battery 
You can use one of our LiPo batteries. Before doing that make sure you're connecting it correctly and that the battery has enough charge. We have a device that allows us to monitor the current charge of the battery at all times. You must have it on the battery constantly when in the Technion to avoid having batteries dropping over the recommended voltage. See the image of the device below. 

![battery charge tester](https://m.media-amazon.com/images/I/61TtfdEh6vL.__AC_SX300_SY300_QL70_FMwebp_.jpg)

Do not attempt to charge a battery unless specifically authorized.
Note: Connecting a battery powers on the Jetson by default so it is recommended that you unplug it when not in use. 

## Connecting using a power jack 
If you do not plan to run the motors or LIDAR you can connect using a power jack. Note that the `teleop` command (more information on this later) will fail if you do not connect a battery since the VESC is not powered.


