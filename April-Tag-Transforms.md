We used apriltags2_ros.  It should be found in the src folder in turtlebot_ws.  The documentation link is: http://wiki.ros.org/apriltags2_ros.  The continuous_detection launch file can be found in the launch folder.  The way to edit which tags to include are able to be detected is in the tags.yaml file in config folder.  This is also where the size of the apriltag can be calibrated. We tried it at 0.168 and that was not working. We are not sure if that was the issue but feel free to play around with it.  To get continuous detection image feed in rviz, press the “add” button. Then press the tab that says “by topic” then scroll to the bottom where it says image for the tags_detection topic.  Then it should display a similar image feed with the notable difference of recognizing apriltags.  This will not add them to the map, but it will get them recognized.


April Tag Transforms Documentation

Line ~25 of tag_localization.py says: angle = np.arctan(robot_x/robot_y)
And then robot_angle = 90 - angle on 26

The trigonometry triangle picture explains this line. We had to use trigonometry to get an unknown angle from a couple known angles and distances. We needed to get the leftmost angle of the triangle within the box in the diagram in order to get the right pose for the transform between the april tag and the robot, so we calculated the angle above it (which we called ‘a’), by doing arctan on the two known sides (x, and y), and then, since the intersection is at a right angle, we can just subtract a from 90 to get the unknown angle we needed. 

We can get a transform between the robot and the tag by asking for the robot_to_tag_pose, and then we get robot_x and robot_y, which are the sum of the tag’s relative hardcoded in position and the robot’s pos.x and pos.y, which are coordinate distances between the robot and the tag.

This code is located in tag_localization.py, but this is an explanation of some of the variables and formulae in that script.
