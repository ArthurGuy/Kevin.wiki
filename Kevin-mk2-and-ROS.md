Install instructions

http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi

Work from directory `cd ~/ros_catkin_ws`

Install dependencies

`rosdep install --from-paths src --ignore-src --rosdistro kinetic -y -r --os=debian:jessie`

Build the workspace

`sudo ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release --install-space /opt/ros/kinetic`


Start ROS
`roscore`