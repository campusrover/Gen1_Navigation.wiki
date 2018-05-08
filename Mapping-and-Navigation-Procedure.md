[RTABMap ROS documentation. Start here before attempting anything with ROS](http://wiki.ros.org/rtabmap_ros)
<p> After reading the above carefully follow below and all should work.</p> 
<p> Turn on the robot (obviously) </p>
<p> Turtlebot Bringup Command: roslaunch turtlebot_bringup minimal.launch</p>

Start rtabmap
Command: roslaunch rtabmap_ros demo_turtlebot_mapping.launch 
* If you want to erase the previous database (BE CAREFUL) launch with roslaunch rtabmap_ros demo_turtlebot_mapping.launch args:=”--delete_db_on_start
* If you want to run in localization only mode, where new data will not be added to the map rtabmap_ros demo_turtlebot_mapping.launch localization:=true

Open up rviz’s robot visualization (You may find that running rviz on the netbook with RTABMap causes it to crash. We found that running rviz from a remote computer works better).
Command: roslaunch turtlebot_rviz_launchers view_robot.launch

Teleop around the environment and RTABMap will build the map:
Teleop Command: roslaunch turtlebot_teleop keyboard_teleop.launch

<p>Or alternatively, set nav goals (preferably closer to the robot), to help procedurally build the map. This is as simple as pressing ‘Set 2d Nav Goal’ in the rviz interface and dragging it to a point on the map. This arrow has a magnitude, so the direction you point it is the pose the robot will aim to emulate. <p/>

<p>RTABMap will save the map in its own custom database, this can be deleted with the above command, however doing this will mean the need to completely remap the space. TODO: Figure out how to save multiple maps and load them based on robots current location (i.e. a volen map, and a schwartz map). </p>
