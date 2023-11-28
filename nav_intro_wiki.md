Navigation introduction
=====================

The navigation on the mbot is currently based on the [ROS navigation stack](http://wiki.ros.org/navigation)

The files for its configuration are located under the mbot_2dnav pkg.

Currently dwa mode is stable and eband is experimental
<br><br>
You can learn more about the navigation stack by visiting the following links:
<br><br>
- map building with SLAM [gmapping](http://wiki.ros.org/gmapping)
- [map server](http://wiki.ros.org/map_server) to publish a .pgm image map to a topic
- localization with particle filter [AMCL](http://wiki.ros.org/amcl)
- [global planner](http://wiki.ros.org/global_planner) using dijkstra algorithm to compute shortest path assuming that the robot is a circle
- [dwa local planner](http://wiki.ros.org/dwa_local_planner) to compute the velocities for the mobile base to follow the global plan
- [eband local planner](http://wiki.ros.org/eband_local_planner) (experimental, use carefully!)
- [costmap2d](http://wiki.ros.org/costmap_2d) to process the laser scanner data into an appropriate representation for the robot to plan/navigate
- [move base](http://wiki.ros.org/move_base) used to integrate all previous components
- [clear costmap recovery behavior](http://wiki.ros.org/clear_costmap_recovery) to help the base when it's no longer to navigate anymore
- [David V. Lu talk on navigation stack](https://vimeo.com/106994708) this video provides a good understanding of the navstack functionalities.

ROS Navigation Tuning Guide 
=====================

- [navigation guide tunning - Kaiyu Zheng](http://kaiyuzheng.me/documents/navguide.pdf)
