Navigation launch procedure
==========================

- Bringup the robot as explained in the [mbot bringup wiki](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/isr_monarch_robot/wikis/bringup_wiki)
- Launch the mbot navigation
```
roslaunch mbot_2dnav 2dnav.launch nav_mode:=dwa
```
- Visualize the navigation related components:

Open rviz, click on the menu bar "File -> Open Config", navigate to "~/catkin_ws/src/isr_monarch_robot/mbot_tools/rviz_configurations" and select the "universal.rviz" file.
- Give a pose estimate
In rviz by using the button 2d Pose Estimate
- Give a nav goal
In rviz by using the button 2d Nav Goal