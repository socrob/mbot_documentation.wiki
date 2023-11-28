**This guide supposes you already have the robot drivers running and the proper map set!**

The first step towards setting up the waypoints begins by launching the navigation of the robot:

       $ roslaunch mbot_2dnav 2dnav.launch

The next step consists on localizing the robot on the map. This can be done by giving a pose estimate on RVIZ and then moving the robot so that the particles converge to an approximate pose.

The script which saves the marked waypoints, outputs to a file in the current directory. So, make sure that you are in the correct path (_Tip:  You can check your current path by typing pwd._). 
With this in mind, to run waypoint saver, just run the following node:

       $ rosrun mcr_navigation_tools save_map_poses_to_file

When this node is running without errors, the set of waypoints can be marked by navigating the robot around the map (using the controller or by sending a move base goal) and stopping whenever you want to set a waypoint. If you do, just type the name of the waypoint you want to save as and press enter. You can continue to do this until you are satisfied. Afterwards just type ctrl+c and ctrl+d to exit the node and save the file.

If the waypoints file is in the proper path, just kill and launch the navigation stack again and it will have the waypoints you have set in the previous step. 
