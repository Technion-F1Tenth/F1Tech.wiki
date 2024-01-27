## Requirements
If you want to create a new package for now make sure your package complies with the following requirements:
1. You have a launch file and (https://roboticsbackend.com/ros2-yaml-params/) and how to create a launch file [here](https://docs.ros.org/en/foxy/Tutorials/Intermediate/Launch/Launch-system.html).
2. Use a `yaml` file to store your parameters. Check how to work with parameters [here]
3. Check the `pure_pursuit` node if you have further issues with the structure. 

## Package creation
You can check the ROS2 Foxy [documentation](https://docs.ros.org/en/foxy/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html). 

Alternatively use the command below:
```
ros2 pkg create --build-type ament_python --node-name [node_name] [package_name]
```
Replacing the node and package name by options of your choosing using `snake_case`. 
