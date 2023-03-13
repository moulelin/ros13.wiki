

Gazebo is a simulator environment with 3D and dynamic simulation features. It is not part of ROS, but is fully 
integrated. For more information You can visit the [Gazebo home page](https://gazebosim.org/home).

### Getting started

If it is not installed yet, then it can be installed with the following command:
~~~
$ sudo apt-get install ros-noetic-gazebo-ros-pkgs ros-noetic-gazebo-ros-control
~~~

Now let's start the Gazebo:

~~~
$ gazebo
~~~

![](pics/ex07_Gazebo1.png)

The biggest part of the window is the simulation's environment, which is currently the default (empty.world). At the top
of this part of the window we see a few buttons for some interactions (camera tilt, lighting setup etc.), and under we 
get information about the current simulation (real time factor, elapsed time in the simulation etc.) we can stop and
continue the simulation there. On the left we have a panel where we have our object tree and properties of objects.

Let's try out this environment. First stop the simulation with the button at the bottom. Then let's add a cube with the
cube button at the top. We can drop our cube where we like. With the "translation mode" button up or with setting the 
property of the object left set the cubes pose to be around 1m high from the ground (z = 1). We can rotate it as well 
with the "rotation mode" button or on the left. Rotate is a bit as You like. When 

![](pics/ex07_Gazebo2.png)

If we start the simulation we will see that it will fall down. Now stop the simulation again and move/rotate the cube to
another position. Now we will add also some force and torque as well. We can do so if we click with the right button 
of the mouse on the `link` og the `unit_box` on the left panel, and we select  "Apply Force/Torque". Set something You
like and click on "Apply All" or the other two apply button. When we start the simulation the force and the torque will
be applied once.

![](pics/ex07_Gazebo3.png)

We can add models that are already pre-made to our world by clicking on the "Insert" tab of the lef panel. This way we
can import models. After connecting to the model database (first time it needs some extra time). Add some models to the
simulation.

![](pics/ex07_Gazebo4.png)

![](pics/ex07_Gazebo5.png)

The simulation's environment is usually defined in a world file. Gazebo has multiple world files by default we can list
them with (there is a lot):
~~~
$ ls /usr/share/gazebo-11/worlds
~~~
Let's open the `cafe.world`:
~~~
$ gazebo worlds/cafe.world
~~~

![](pics/ex07_Gazebo6.png)

### Making our own buildings

We can also make our own worlds, and we even have a built-in functionality to help the making of buildings. Let's make a
package for this first:
~~~
$ cs
$ catkin_create_pkg ex07 roscpp rospy std_msgs actionlib actionlib_msgs
$ roscd ex07
$ mkdir worlds
~~~

We will make the following building:

![](pics/ex07_floorplan.png)

You will also need to download it (to your packages root for example) from [here](https://gitlab.com/aidept_mitsz/ros-for-non-robot-specialists/-/blob/main/additional_files/floorplan.png)

If we reopen the Gazebo, then we can start to make our building by clicking the "Edit / Building Editor". Name our model
as `My_Home` and import the plan (`floorplan.png`) from the package.

![](pics/ex07_Gazebo7.png)

![](pics/ex07_Gazebo8.png)

With "Save As" save the model, then exit the editor and also save the simulation environment to a worldfile called 
`ex07_house.world`.

Now we can open it from the command line by giving the path to the command:
~~~
$ gazebo ~/catkin_ws/src/ex07/worlds/ex07_house.world
~~~

### Moving a mobile robot in the environment

Let's continue to structure our project:
~~~
$ roscd ex07
$ mkdir launch
$ mkdir meshes
$ mkdir rviz
$ mkdir urdf
~~~

Download the following files to the following directories:

- [spawn_bot.launch](https://gitlab.com/aidept_mitsz/ros-for-non-robot-specialists/-/blob/main/ex07/launch/spawn_bot.launch)
 --> launch
- [world.launch](https://gitlab.com/aidept_mitsz/ros-for-non-robot-specialists/-/blob/main/ex07/launch/world.launch) -->
launch
- [deptAI_bot.stl](https://gitlab.com/aidept_mitsz/ros-for-non-robot-specialists/-/blob/main/ex07/meshes/deptAI_bot.stl)
--> meshes
- [wheel.dae](https://gitlab.com/aidept_mitsz/ros-for-non-robot-specialists/-/blob/main/ex07/meshes/wheel.dae) --> 
meshes
- [deptAI_world.rviz](https://gitlab.com/aidept_mitsz/ros-for-non-robot-specialists/-/tree/main/ex07/rviz) --> rviz
- [deptAI_bot.gazebo](https://gitlab.com/aidept_mitsz/ros-for-non-robot-specialists/-/blob/main/ex07/urdf/deptAI_bot.gazebo)
--> urdf
- [deptAI_bot.xacro](https://gitlab.com/aidept_mitsz/ros-for-non-robot-specialists/-/blob/main/ex07/urdf/deptAI_bot.xacro)
--> urdf
- [materials.xacro](https://gitlab.com/aidept_mitsz/ros-for-non-robot-specialists/-/blob/main/ex07/urdf/materials.xacro)
--> urdf

We will need a package for the odomerty to work:
~~~
$ sudo apt install ros-noetic-hector-trajectory-server
~~~

And we can launch our robot:
~~~
$ roslaunch ex07 spawn_bot.launch
~~~

And now we can move the robot with the arrow keys.

![](pics/ex07_RViz.png)

### Navigation with a mobile robot

In the next section, we will briefly review one of the most important background tasks of mobile robots, which is 
mapping and localization.

For mobile robots, getting from A to B requires the ability to navigate in their environment. For this
the following conditions are essential:

- having a map of the environment
- knowing the current position on the map
- route planning/selection
- obstacle avoidance

We can use an existing map (compatibility issues, etc.) or have the robot make one while it is operating. The two type 
of maps that are in our interest are topological (metro map) and metric (world map) maps. Both have their advantages 
and disadvantages so their usage is based on the task at hand.

It is called [SLAM (simultan localization and Mapping)](https://en.wikipedia.org/wiki/Simultaneous_localization_and_mapping)
when the robot is simultaneously makes the map and tries to locate its position on the map. W will use `gmapping` during
this lesson.

SLAMs one part is the localization it can be 2 kind:
- Global
  - gives the global coordinates (like on a world map)
  - mostly less accurate than the local solutions
  - GPS, Wifi-hotspot, phone triangulation based solutions
- Local
  - gives the position based on the on-board sensors of the robot
  - can be much precise, than the global solutions
  - Lidar and on-board based solutions

### Prerequisites

We will need a new robot for this task. ROBOTIS has available small sized mobile robots and full package background for 
them. Let's download these packages, and use one TurtleBot3 Burger like on the figure below:

![](pics/ex07_TB3Burger.png)

We install the packages based on the [installation guide of the TurtleBot3](https://emanual.robotis.com/docs/en/platform/turtlebot3/quick-start/):
~~~
$ sudo apt install ros-noetic-joy ros-noetic-teleop-twist-joy \
  ros-noetic-teleop-twist-keyboard ros-noetic-laser-proc \
  ros-noetic-rgbd-launch ros-noetic-rosserial-arduino \
  ros-noetic-rosserial-python ros-noetic-rosserial-client \
  ros-noetic-rosserial-msgs ros-noetic-amcl ros-noetic-map-server \
  ros-noetic-move-base ros-noetic-urdf ros-noetic-xacro \
  ros-noetic-compressed-image-transport ros-noetic-rqt-image-view \
  ros-noetic-gmapping ros-noetic-navigation ros-noetic-interactive-markers
  
$ source /opt/ros/noetic/setup.bash
$ sudo apt install ros-noetic-turtlebot3-msgs
$ sudo apt install ros-noetic-turtlebot3
$ sudo apt install ros-noetic-hls-lfcd-lds-driver
$ sudo apt install ros-noetic-dynamixel-sdk
~~~

After this we will need to clone some extra packages from the developers and build them:
~~~
$ cs
$ git clone -b noetic-devel https://github.com/ROBOTIS-GIT/turtlebot3.git
$ git clone -b noetic-devel https://github.com/ROBOTIS-GIT/turtlebot3_simulations
$ cw
$ catkin_make
~~~

If we finished with the installation let's try out:

~~~
[Terminal 1]: $ roscore
[Terminal 2]: $ export TURTLEBOT3_MODEL=burger
[Terminal 2]: $ roslaunch turtlebot3_gazebo turtlebot3_world.launch
~~~

Now we have a Gazebo simulation with the TurtleBot3 Burger in a turtle-like arena:

![](pics/ex07_GazeboBurger.png)

Let's move the robot

~~~
[Terminal 3]: $ export TURTLEBOT3_MODEL=burger
[Terminal 3]: $ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch
~~~

HINT: If You don't want to do the export every time in a new terminal then write the export line with the type of 
Turtlebot3 You like (`burger`, `waffle`, `waffle_pi`).
~~~
$ echo 'export TURTLEBOT3_MODEL=burger' >> ~/.bashrc
~~~

Now that we installed and checked the installation let's get back to the SLAM task.

### SLAM with the robot

We can start a new Gazebo simulation. We will place our turtlebot into a house, and also we will launch a teleop_key
for the robot:

~~~
[Terminal 2]: $ roslaunch turtlebot3_gazebo turtlebot3_house.launch
[Terminal 3]: $ roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch
~~~

![](pics/ex07_SLAM1.png)

We can start a SLAM node after the start of the simulation and the teleoperation:
~~~
[Terminal 4]: $ roslaunch turtlebot3_slam turtlebot3_slam.launch slam_methods:=gmapping
~~~

![](pics/ex07_SLAM2.png)

Now we see the result of the map making. Move the robot around the house and when the exploration is done save the map.

~~~
[Terminal 5]: $ rosrun map_server map_saver -f ~/catkin_ws/src/ex07/map
~~~

And finally The navigation part, we need to load the previously saved map also:

~~~
[Terminal 6]: $ roslaunch turtlebot3_navigation turtlebot3_navigation.launch map_file:=$HOME/catkin_ws/ex07/map.yaml
~~~

If we have done everything we should see something like this:

![](pics/ex07_SLAM4.png)

We need to select the position and orientation of the robot on the screen for this the "2D Pose Estimate" will be needed.
It is possible that You will need a few try when it will locate the robot correctly, if not then with the teleop_key
move the robot to a point where it can see more walls and can locate itself more easily.

![](pics/ex07_SLAM5.png)

The map is more-or-less aligned. Now we can navigate the robot with the "2D Nav Goal". It will mark the calculated
trajectory with a black line.

In the [next lesson](docs/Sensor-Simulation-1) we will learn about the simulation of sensors.





