# Basic information
For all these commands to work you will need to have the F1TENTH stack running, to do that you will need to run the `teleop` command in a different terminal window or tab before running any of the commands below. Learn more about the `teleop` command [here](https://github.com/Technion-F1Tenth/F1Tech/wiki/Running-the-car#the-teleop-command).

## Run a reactive planner 
If you want to run our reactive node you can just use the following command:
```
ros2 run driving reactive_node
```
## Creating a map
If you want to create a map you will need to simultaneously run the following commands in different windows. 

1. Run `teleop`
2. Run a map command
There are currently two alternatives to the map command. 
    ```
    ros2 launch slam_toolbox online_async_launch.py params_file:=src/f1tenth_system/f1tenth_stack/config/f1tenth_online_async.yaml
    ```
    or 
    ```
    ros2 launch slam_toolbox online_sync_launch.py params_file:=src/f1tenth_system/f1tenth_stack/config/f1tenth_online_async.yaml
    ```
    In general we have obtained better results using the sync version. 
3. Start reactive_node.
4. You might get a dropping laser message, it’s fine if you get a map. It’s not if you do not. Restart the teleop. 
5. Use the slam_toolbox plugin to save the maps. The following command saves the map to a file named `map_name`:
    ```
    ros2 run nav2_map_server map_saver_cli -f map_name
    ```  