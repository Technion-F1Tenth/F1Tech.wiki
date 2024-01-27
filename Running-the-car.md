## Bluetooth Connection
Once you have code you want to run or something you want to test, you can run the car. To do so you will first have to connect the controller using Bluetooth. If you're struggling to connect you can re-pair the controller by using the combination of the `SHARE + Center button` to enter the PS4 controller into pairing mode. You should have the controller connected at all times since it allows for a safer operation of the car. 

## The `teleop` command

The F1TENTH car has a lot of nodes that need to be running on the background for our code to work such as the LIDAR node ([urg_node](https://github.com/ros-drivers/urg_node) or the F1TENTH System [package](https://github.com/f1tenth/f1tenth_system). To start all of them simultaneously you can use the `teleop` alias. In the background it runs the following command:

```
ros2 launch f1tenth_stack bringup_launch.py
```

## Visualizing the data

After starting the car's systems you might want to be able to visualize the different data streams that are available. An easy and multiplatform way to do that is to is using [Foxglove](https://foxglove.dev/). Note that we have a team template in Foxglove. To be able to access the data you will need to start a `rosbridge` server using the following command:
```
ros2 launch rosbridge_server rosbridge_websocket_launch.xml 
```

## Running code 

The car runs ROS2 Foxy. If you want to run a package you can use the following command:
```
ros2 run package_name node_name
```
Replacing `package_name` and `node_name` with the name of the package and node you want to run. 

Alternatively you can run the content of a launch file using the following command:
```
ros2 launch package_name launch_file_name 
```
Replacing `package_name` and `launch_file_name` with the name of the package and launch file you want to run. 


