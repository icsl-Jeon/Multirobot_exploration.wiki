# gmapping preliminary 

* spawner: publish:  { tf info, Laserscan data from depth camera}
* mapper : subscribe: {info from spawner} publish: {map}

**two packages are required** 
## simulator
turtlebot_gazebo : https://github.com/turtlebot/turtlebot_simulator/

## app for gmapping 
turtlebot_navigation :  https://github.com/turtlebot/turtlebot_apps

http://wiki.ros.org/turtlebot_navigation/Tutorials

## Tutorial 

### initial bringing up in gazebo 
```
roslaunch turtlebot_gazebo turtlebot_world.launch
roslaunch turtlebot_teleop keyboard_teleop.launch
```

### gmapping and teleoperation demo for one turtlebot 
```
roslaunch turtlebot_gazebo turtlebot_world.launch 
roslaunch turtlebot_gazebo gmapping_demo.launch 
roslaunch turtlebot_teleop keyboard_teleop.launch
roslaunch turtlebot_rviz_launchers view_navigation.launch 
```

### gmapping wrapper for custom namespace 
comment




# Multi robot SLAM 
http://wiki.ros.org/multirobot_map_merge


# Exploration 
http://wiki.ros.org/explore_lite

