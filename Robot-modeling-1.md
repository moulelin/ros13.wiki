

So far we learned how to operate and analyze our system, then we learned how to make nodes that can communicate with
each other. Now we start to learn how to model a robot and an environment in ROS. We will learn about URDF files which
are the description files of a robot, and we will make a robot arm. After that we will learn about Gazebo the system
that will help us to simulate the operations with robots.

### Some theoretical background about URDFs

[URDF](http://wiki.ros.org/urdf) stands for the Unified Robot Description Format, which is usually an XML based DSML 
(domain specific modelling language). It contains the parameters of the described robot (geometric, kinematic, dynamic)
and other metadata. This description language is designed so that it is also readable for human and machine.

The basic elements of a URDF files are the [link](http://wiki.ros.org/urdf/XML/link)s and 
[joint](http://wiki.ros.org/urdf/XML/joint)s:
- Links are the structural parts of a robot which are modelled as rigid bodies (modelled as non-deformable solid bodies 
in mechanics).
- Joints are the parts of the robot that connects links. (Joints are usually categorized into two category which are the
rotation- and the translation joints.)

Now we can construct our first robot description file. Let's make a robot that has two links and one joint between them:

~~~
<robot name="robot1">

   <link name="Link1"  />
   
   <joint name="Joint" type="...">
      <parent link="Link1"/>
      <child link="Link2"/>
   </joint>
   
   <link name="Link2"/>

</robot>
~~~
First we give the name of the robot, then we make two links (link1 and link2), and finally we connect the two link with 
a joint. And we are getting something like this:

![](pics/ex05_robot1.png)

We left out the type of the joint which will determinate the type of the constraint that it is representing in URDF we
can use 6 types of joints:
- Fixed - this joint connects the two link rigidly (all 6 DOF is disabled, it is like "glued" together)
- Revolut -  this kind of joint lets the two link to rotate relatively to each other around an axis, but only between a
range.
- Continuous - this joint is the same as Revolut (enables rotation around one axis), only it has no limits in the 
rotation.
- Prismatic - enables translational movement along one axis.
- Planar - enables two dimensional movement
- Floating - enables all 6 DOF (degree of freedom), 3 rotations and 3 translations along the three axis.

One joint only can have one type at the time.

The main standard for the URDFs is the [REP103](https://www.ros.org/reps/rep-0103.html) of which our main takeaway is:

- usage of right-handed coordinate system (X+ is the forward, Y+ is the left, Z+ is the upward)
- usage of SI units of measure (meter, radian etc.)

Usage of URDFs can be sometimes a little time-consuming because of the repeatedly written code. Later we will see how to
use Xacro which is a macro language that can save us a lot of time.

The visualization will be first in [RViz](http://wiki.ros.org/rviz) which is the visualization package of ROS.


### Some prerequisites:
We will need (not for only this exercise, but all exercises where we are simulating robots) the 
[robot_state_publisher](http://wiki.ros.org/robot_state_publisher). If it is not already installed then we install it:

~~~
$ sudo apt-get install ros-noetic-robot-state-publisher
$ sudo apt-get install ros-noetic-controller-manager
$ sudo apt-get install ros-noetic-joint-state-controller
$ sudo apt-get update
~~~

Now we are ready to start making our first real robot.

### Our first robot with URDF

We will make a 5 DOF robotic arm (this means now that it has 5 joints with one DOF enabled in each joint). First we
will simulate it only visually (with RViz) and after that we can also make some very basic control. Let's see what
the robot should look like:

![](pics/ex05_robot2.png)

First let's make a package for the exercise called ex05 after we started a roscore. We make a directory for the URDF
files, launch files and for the RViz

~~~
$ cs
$ catkin_create_pkg ex05 controller_manager joint_state_controller robot_state_publisher
$ roscd ex05
$ mkdir urdf
$ mkdir launch
$ mkdir rviz
~~~

Now we have structured our package. Let's fill it. First we will make our URDF file, and we will make it as a Xacro 
file, so we can modify it later in that direction.

~~~
$ cd urdf
$ touch robot2.xacro
$ nano robot2.xacro
~~~

First we define the version of the XML and we name our robot and the xml namespace:

~~~
<?xml version="1.0" ?>

<robot name="robot2" xmlns:xacro="http://www.ros.org/wiki/xacro">

</robot>
~~~

We make our first link between the robot tags. We name is as "base_link" it will have an origin (centers position and
orientation relatively from the center of the coordinate system) of this rigid body (this time it will be in the middle
of the body, so we will have it on the surface) according to the figure above, and box shape and size according to the 
figure above as well.

~~~
    <link name ="base_link">
        <visual>
            <origin rpy ="0 0 0 " xyz="0 0 0.25"/>
            <geometry>
                <box size="1 1 0.5"/>
            </geometry>
        </visual>
    </link>
~~~

We also make the next link called `link_01` according to the figure above.

~~~
    <link name = "link_01">
        <visual>
            <origin rpy = "0 0 0 " xyz="0 0 0.2"/>
            <geometry>
                <cylinder radius="0.35" length="0.4"/>
            </geometry>
        </visual>
    </link>
~~~

Now that we have two links we can connect them. The figure above says that this joint will be the `J_0` which is a
revolute type joint, that is between the two links (has an origin between them) and has a rotational axis Z.

~~~
    <joint name="J_0" type ="revolute">
        <axis xyz="0 0 1"/>
        <limit effort="1000.0" lower="-3.14" upper="3.14" velocity = "0.5"/>
        <origin rpy="0 0 0" xyz="0 0 0.5"/>
        <parent link="base_link"/>
        <child link="link_01"/>
    </joint>
~~~

We also added the limit tag. This tag is not so important to understand (we will learn it later) because currently we
will only visualize the robot and not control. Obviously this tag has the limitations of the joint.

Our description file should look like the following:

~~~
<?xml version="1.0" ?>

<robot name="robot2" xmlns:xacro="http://www.ros.org/wiki/xacro">

    <link name ="base_link">
        <visual>
            <origin rpy ="0 0 0 " xyz="0 0 0.25"/>
            <geometry>
                <box size="1 1 0.5"/>
            </geometry>
        </visual>
    </link>

    <joint name="J_0" type ="revolute">
        <axis xyz="0 0 1"/>
        <limit effort="1000.0" lower="-3.14" upper="3.14" velocity = "0.5"/>
        <origin rpy="0 0 0" xyz="0 0 0.5"/>
        <parent link="base_link"/>
        <child link="link_01"/>
    </joint>

    <link name = "link_01">
        <visual>
            <origin rpy = "0 0 0 " xyz="0 0 0.2"/>
            <geometry>
                <cylinder radius="0.35" length="0.4"/>
            </geometry>
        </visual>
    </link>

</robot>
~~~

It is very important to notice that we gave the origin of `link_01` relatively to the joint `J_0` that is because we
build up our robot with relative positioning (World coordinate system and `J_0` and so to the end of the robot. Also,
the links have similar logic just they are relatively positioned to the joint that has them as child link).

Now let's visualize this. We make a launch file that will open the RViz and loads our robot in it:
~~~
$ roscd ex05
$ cd launch
$ touch robot2_rviz.launch
~~~

And the content should be:

~~~
<launch>

  <param name="robot_description" command="$(find xacro)/xacro --inorder '$(find ex05)/urdf/robot2.xacro'"/>

  <!-- we combine the joint values -->
  <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher"/>

  <!-- we start Rviz -->
  <node name="rviz" pkg="rviz" type="rviz" />

  <!-- sending joint values -->
<arg name="use_gui" default="true" doc="Should the joint_state_publisher use a GUI for controlling joint states" />
<node pkg="joint_state_publisher" type="joint_state_publisher" name="joint_state_publisher" output="screen" unless="$(arg use_gui)" />
<node pkg="joint_state_publisher_gui" type="joint_state_publisher_gui" name="joint_state_publisher_gui" output="screen" if="$(arg use_gui)" />

</launch>
~~~

Now we can build our package.

~~~
$ cw
$ catkin_make
$ $ roslaunch ex05 robot2_rviz.launch
~~~

You should be faced with the following:

![](pics/ex05_rviz1.png)

If we set the Fixed Frame option to the `base_link` and then with the "Add" button down we add the "Axes" and the 
"Robot Model". And finally under the Axes we modify the radius of the coordinate system to 0.02, then we will have
the following:

![](pics/ex05_rviz2.png)

If we save the configuration with wht "File/Save Config As" then we can load it in a new launch. Let's save it as 
`config.rviz` and modify the launch file so the following line:
~~~
<node name="rviz" pkg="rviz" type="rviz" />
~~~

will look like this:
~~~
<node name="rviz" pkg="rviz" type="rviz" args="-d $(find ex05)/rviz/config.rviz" />
~~~


### Your Turn1
Finalize the file according to the figure above (5 DOF robotic arm) so it will look like this:

![](pics/ex05_rviz3.png)

You can also move the joints with the `joint_state_publisher_gui` that is also started with the launch file.

### Usage of Xacro

We learned so far how to make robot description files. What can we say is that it is very repetitive and even with a
super simple 5DOF robot arm we got a code that has nearly 100 lines, which makes the writing more vulnerable for 
"little" mistakes. Let's learn how to use Xacro to make our URDF file a bit lighter.

First we make the file that will contain the macros:
~~~
$ roscd ex05
$ cd urdf
$ touch links_joints.xacro
~~~

As previously we add the xml version and the robot tag:

~~~
<?xml version="1.0" ?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">

</robot>
~~~

The first macro that we will write is the macro for the joints:
~~~
  <xacro:macro name="m_joint" params="name type axis_xyz origin_rpy origin_xyz parent child limit_e limit_l limit_u limit_v">
    <joint name="${name}" type="${type}">
      <axis xyz="${axis_xyz}" />
      <limit effort="${limit_e}" lower="${limit_l}" upper="${limit_u}" velocity="${limit_v}" />
      <origin rpy="${origin_rpy}" xyz="${origin_xyz}" />
      <parent link="${parent}" />
      <child link="${child}" />
    </joint>
  </xacro:macro>
~~~

On the first line we can see that we define a macro that has a name `m_joint`, and has 11 parameters. The next lines 
will be the lines that will be inserted.

The whole content should look like:
~~~
<?xml version="1.0" ?>
<robot xmlns:xacro="http://www.ros.org/wiki/xacro">

  <xacro:macro name="m_joint" params="name type axis_xyz origin_rpy origin_xyz parent child limit_e limit_l limit_u limit_v">
    <joint name="${name}" type="${type}">
      <axis xyz="${axis_xyz}" />
      <limit effort="${limit_e}" lower="${limit_l}" upper="${limit_u}" velocity="${limit_v}" />
      <origin rpy="${origin_rpy}" xyz="${origin_xyz}" />
      <parent link="${parent}" />
      <child link="${child}" />
    </joint>
  </xacro:macro>

</robot>
~~~

Let's move on to the next file. We will modify our previous file, so we can make a copy of it and name it as 
`robot2_2.xacro`:
~~~
$ touch robot2_2.xacro
~~~

We give the xml version and the robot tag. Inside the robot tag we create a new tag what will include our previous file:
~~~
<?xml version="1.0" ?>

<robot name="robot2_2" xmlns:xacro="http://www.ros.org/wiki/xacro">

  <!-- Start of Includes-->
  <xacro:include filename="$(find ex05)/urdf/links_joints.xacro" />
  <!-- End of Includes -->
  
</robot>
~~~

After this we simply change the `J_0` joint's definition to the following:
~~~
 <xacro:m_joint name="J_0" type="revolute"
                 axis_xyz="0 0 1"
                 origin_rpy="0 0 0" origin_xyz="0 0 0.5"
                 parent="base_link" child="link_01"
                 limit_e="1000" limit_l="-3.14" limit_u="3.14" limit_v="0.5" />
~~~

We can see that this macro call is a one-liner (and only for the better understandability is it separated to multiple 
lines)

You should have something like:
~~~
<?xml version="1.0" ?>

<robot name="robot2_2" xmlns:xacro="http://www.ros.org/wiki/xacro">

  <!-- Start of Includes-->
  <xacro:include filename="$(find ex05)/urdf/links_joints.xacro" />
  <!-- End of Includes -->

  <!-- Start of robot description -->
   <link name ="base_link">
        <visual>
            <origin rpy ="0 0 0 " xyz="0 0 0.25"/>
            <geometry>
                <box size="1 1 0.5"/>
            </geometry>
        </visual>
    </link>

  <xacro:m_joint name="J_0" type="revolute"
                 axis_xyz="0 0 1"
                 origin_rpy="0 0 0" origin_xyz="0 0 0.5"
                 parent="base_link" child="link_01"
                 limit_e="1000" limit_l="-3.14" limit_u="3.14" limit_v="0.5" />


    <link name = "link_01">
        <visual>
            <origin rpy = "0 0 0 " xyz="0 0 0.2"/>
            <geometry>
                <cylinder radius="0.35" length="0.4"/>
            </geometry>
        </visual>
    </link>
    
    ...
  
</robot>
~~~


### Your Turn2

- Modify the content of the `links_joints.xacro` so it will have a macro for the cylindrical links. Call the macro 
`m_link_cylindric`
- modify the `robot2_2.xacro` so it will use the macros, and only the base link will be writen in the original way.
- Make a launch file called `robot2_2_rviz.launch` that will have the following content:
~~~
<launch>

  <param name="robot_description" command="$(find xacro)/xacro --inorder '$(find ex05)/urdf/robot2_2.xacro'"/>

  <!-- Combine joint values -->
  <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher"/>

  <!-- Show in Rviz   -->
 <!-- <node name="rviz" pkg="rviz" type="rviz" /> -->

  <!-- if you saved the config then you can use this line -->
  <node name="rviz" pkg="rviz" type="rviz" args="-d $(find ex05)/rviz/config.rviz" />

  <!-- send joint values -->
<arg name="use_gui" default="true" doc="Should the joint_state_publisher use a GUI for controlling joint states" />
<node pkg="joint_state_publisher" type="joint_state_publisher" name="joint_state_publisher" output="screen" unless="$(arg use_gui)" />
<node pkg="joint_state_publisher_gui" type="joint_state_publisher_gui" name="joint_state_publisher_gui" output="screen" if="$(arg use_gui)" />

</launch>
~~~

If You have similar result than previously, then well done You finished this lecture.

In the [next lecture](docs/Robot-modeling-2) we will learn how to modify these files, so they will have physical
properties like mass and inertias, collision properties, and we will finalize this project with a very simple control
system for the robotic arm.


