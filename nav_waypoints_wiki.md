Learn to save and use waypoints
=============================

- [Bringup](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/isr_monarch_robot/wikis/bringup_wiki) the robot and launch the [mbot navigation stack](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/isr_monarch_robot/wikis/nav_launch_wiki) and make sure your robot is localized
- The script which saves the robot waypoints, outputs the data to a file in the current directory. So, make sure that you are in the correct path
```
roscd mbot_world_model/maps
```
- Run the tool for saving waypoints to a text file
```
rosrun mcr_navigation_tools save_base_map_poses_to_file
```
- Move the robot's base to the first waypoint by using the [joypad](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/isr_monarch_robot/wikis/joypad_wiki)
- Type the name of the waypoint you want to save as and press enter
- Move the robot's base to the second waypoint
- Type the name of the waypoint you want to save as and press enter
- ...
- press ctrl + d when done

Or you can use a GUI to insert and visualize waypoints:

- Open the GUI
```
rosrun mbot_map_editor mbot_map_editor_node
```
- Load a map (yaml format)
- Choose the "Marker" option and click on the map where you want to create a waypoint
- Save the waypoints as a .yaml file since the navigation system uses this format
- If you want to see waypoints in an existing file, load that file in "Marker"
- Go to ~/mbot_navigation/mbot_map_editor if you want to check the script and the documentation