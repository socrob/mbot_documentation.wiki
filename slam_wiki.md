Create a map (with gmapping slam)
===============================

**NEW**: to make a better map, first read [using cartographer](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/isr_monarch_robot/blob/kinetic/mbot_navigation/mbot_2dnav/ros/doc/cartographer.md).

- First, bringup so that all sensors and the joypad node are available
```
bringup_mbot
```

- Launch the SLAM node (gmapping) to start building the map
```
roslaunch mbot_2dnav 2dslam.launch
```

- Open rviz to visualize the map that is been created
```
rosrun rviz rviz
```

- Move the robot in the environment manually using the joypad until the map is finished (see map in rviz)

- **Save the map**
```
roscd mbot_world_model/maps
mkdir my_map_name && cd my_map_name
rosrun map_server map_saver
```

The map will be saved as map.pgm and map.yaml files in the current location (overriding the previous files if they already existed).

**It is advisable to save the map from time to time**, in case something goes wrong (running out of batteries, for example!)
