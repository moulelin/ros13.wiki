
In the [previous lecture](docs/Robor-modeling-1) we learned how to make a model of our robot with URDF and Xacro. In 
this lesson we will learn about how to add to this model physical properties like: mass, inertias, collision properties,
 and we will also learn to make a very simple controller for the robot arm.

More information is available [here](http://wiki.ros.org/urdf/Tutorials/Adding%20Physical%20and%20Collision%20Properties%20to%20a%20URDF%20Model)

Probably if You finished the last practice, then You came up with a macro that is very similar to the following (except
that it was for the cylindrical parts):
~~~
  <xacro:macro name="m_link_box" params="name origin_xyz origin_rpy size ">
    <link name="${name}">
      <visual>
        <origin rpy="${origin_rpy}" xyz="${origin_xyz}" />
        <geometry>
          <box size="${size}"/>
        </geometry>
      </visual>
    </link>
  </xacro:macro>
~~~

### Your Turn 1

To prepare the current lessons files You will need to:
1. Make a package for the current lesson named: `ex06`.
2. Copy the RViz directory and the RViz config file to the new package.
3. Copy Your last URDF file (the Xacro file where all elements of the robot is defined by a macro except the `base_link`.
) to the package's urdf directory and rename it to `robot2_final.xacro`.
4. Copy Your last version of the `links_joint.xacro` and rename it to `links_joints.xacro` if needed.

### Adding the collisions

With this macro the problem is  that it can  collide into anything, and we will not know in the simulation. That is 
because currently, in the simulation, it has only visual properties. Now let's add the collision properties of the 
parts, before the visual tag in the `links_joints.xacro`:
~~~
      <collision>
        <origin rpy="${origin_rpy}" xyz="${origin_xyz}" />
        <geometry>
          <box size="${size}" />
        </geometry>
      </collision>
~~~

Now we will use simply the same geometry that we used in the visual part. However, in more precise tasks You should 
consider whether it is enough or You need something else.

### Adding mass and inertia

We will need to add the physical parameters of the robot like the masses of the links and the inertias. The mass
is very simple it is the heaviness of the part, but the inertias are a bit trickier. We usually here think the
rotational inertia which is given usually by a (3 x 3) symmetric tensor and we will need to give 6 element of it (since
it is symmetric). For simple objects you can see the tensors in the [wikipedia](https://en.wikipedia.org/wiki/List_of_moments_of_inertia#List_of_3D_inertia_tensors)

Now let's add the inertia tag in the `links_joints.xacro`:
~~~
      <inertial>
        <mass value="${mass}" />
        <origin rpy="${origin_rpy}" xyz="${origin_xyz}" />
        <inertia ixx="${ixx}" ixy="${ixy}" ixz="${ixz}" iyy="${iyy}" iyz="${iyz}" izz="${izz}" />
      </inertial>
~~~

Since we added new parameters we also need to change the list in the first row to:
~~~
 <xacro:macro name="m_link_box" params="name origin_xyz origin_rpy size mass ixx ixy ixz iyy iyz izz">
~~~

The macro should look like the following:

~~~
  <xacro:macro name="m_link_box" params="name origin_xyz origin_rpy size mass ixx ixy ixz iyy iyz izz">
    <link name="${name}">
      <inertial>
        <mass value="${mass}" />
        <origin rpy="${origin_rpy}" xyz="${origin_xyz}" />
        <inertia ixx="${ixx}" ixy="${ixy}" ixz="${ixz}" iyy="${iyy}" iyz="${iyz}" izz="${izz}" />
      </inertial>
      <collision>
        <origin rpy="${origin_rpy}" xyz="${origin_xyz}" />
        <geometry>
          <box size="${size}" />
        </geometry>
      </collision>
      <visual>
        <origin rpy="${origin_rpy}" xyz="${origin_xyz}" />
        <geometry>
          <box size="${size}" />
        </geometry>
      </visual>
    </link>
  </xacro:macro>
~~~

### Your Turn 2

Now it is Your turn to make the links more accurate:
1. Modify the `links_joints.xacro` so the cylindrical links will have the collision and inertia tags-
2. Modify the `robot2_final.xacro` so: 
   1. The base link will use the macro above
   2. The cylindrical parts will use the macro You just made in the `links_joints.xacro`

The parameters should be the following:

base_link: `mass="1024" ixx="170.667" ixy="0" ixz="0" iyy="170.667" iyz="0" izz="170.667"`\
link_01: `mass="157.633" ixx="13.235" ixy="0" ixz="0" iyy="13.235" iyz="0" izz="9.655"`\
link_02: `mass="57.906" ixx="12.679" ixy="0" ixz="0" iyy="12.679" iyz="0" izz="0.651"`\
link_03: `mass="57.906" ixx="12.679" ixy="0" ixz="0" iyy="12.679" iyz="0" izz="0.651"`\
link_04: `mass="57.906" ixx="12.679" ixy="0" ixz="0" iyy="12.679" iyz="0" izz="0.651"`\
link_05: `mass="18.056" ixx="0.479" ixy="0" ixz="0" iyy="0.479" iyz="0" izz="0.204"`

Before we launch the robot we will need to install Gazebo if it is not installed jet:
~~~
$ sudo apt-get install ros-noetic-gazebo-ros-pkgs ros-noetic-gazebo-ros-control
~~~

Now let's launch our simulation in Gazebo. Now it is enough to now that Gazebo has dynamics simulation what we will need
this time as well. We make a launch file in the launch folder:
~~~
$ touch spawn_robot2_final.launch
~~~

The content should be:
~~~
<?xml version="1.0" encoding="UTF-8"?>
<launch>

    <group>

        <!-- Robot model -->
        <param name="robot_description" command="$(find xacro)/xacro --inorder '$(find ex06)/urdf/robot2_final.xacro'" />
        <arg name="x" default="0"/>
        <arg name="y" default="0"/>
        <arg name="z" default="0.25"/>

        <node name="gazebo" pkg="gazebo_ros" type="gazebo"
                args="$(find gazebo_ros)/launch/empty.world" respawn="false" output="screen"/>
        <!-- Spawn -->
        <node name="spawn_robot2" pkg="gazebo_ros" type="spawn_model" output="screen"
                args="-urdf -param robot_description -model robot2_final -x $(arg x) -y $(arg y) -z $(arg z)" />

    </group>

</launch>
~~~

What will be interesting this time? We will get a robot that has the initial joint angles as we previously had in RViz,
but now our robot collapses.

![](pics/ex06_Gazebo1.png)

![](pics/ex06_Gazebo2.png)

### Defining Joint Transmissions

First we will need some packages installed if they are not installed already:
~~~
$ sudo apt-get install ros-noetic-effort-controllers
$ sudo apt-get install ros-noetic-joint-state-controller
$ sudo apt-get install ros-noetic-gazebo-ros-control
~~~

So far our robot has its visual, collision and physical properties. This got us to the point that we have a robot, that
collapses all the time. Now we will set virtual motors and joint properties (like friction etc.) to make it more
realistic and to control the angles of the joints. For this we will use in our macros the [transmission tag]
(http://wiki.ros.org/urdf/XML/Transmission). Let's have an overview on the tag:

~~~
transmission name="simple_trans">
  <type>transmission_interface/SimpleTransmission</type>
  <joint name="foo_joint">
    <hardwareInterface>EffortJointInterface</hardwareInterface>
  </joint>
  <actuator name="foo_motor">
    <mechanicalReduction>50</mechanicalReduction>
    <hardwareInterface>EffortJointInterface</hardwareInterface>
  </actuator>
</transmission>
~~~

We can see that we have three separate parts, one for the type, one for the joint's properties and one for the virtual
motor's (actuator) properties inside the joint. Now let's add this to the macros of the joint, so they will look like 
this:

~~~
  <xacro:macro name="m_joint" params="name type axis_xyz origin_rpy origin_xyz parent child limit_e limit_l limit_u limit_v">
    <joint name="${name}" type="${type}">
      <axis xyz="${axis_xyz}" />
      <limit effort="${limit_e}" lower="${limit_l}" upper="${limit_u}" velocity="${limit_v}" />
      <origin rpy="${origin_rpy}" xyz="${origin_xyz}" />
      <parent link="${parent}" />
      <child link="${child}" />
    </joint>

  <transmission name="trans_${name}">
    <type>transmission_interface/SimpleTransmission</type>
    <joint name="${name}">
      <hardwareInterface>EffortJointInterface</hardwareInterface>
    </joint>
    <actuator name="motor_${name}">
      <mechanicalReduction>1</mechanicalReduction>
      <hardwareInterface>EffortJointInterface</hardwareInterface>
    </actuator>
  </transmission>
  </xacro:macro>
~~~

### Controllers in the joints

Now that we have our virtual actuators in the joints, we can start to control them. We will need a configuration file
that will describe the individual actuators in the joints. Let's make a directory for it and the `joints.yaml` inside:

~~~
$ roscd ex06
$ mkdir config
$ cd config
$ touch joints.yaml
~~~

The content of the file should be:

~~~
robot2:
  # Publish all joint states -----------------------------------
  joint_state_controller:
    type: joint_state_controller/JointStateController
    publish_rate: 50

  # Position Controllers ---------------------------------------
  joint0_position_controller:
    type: effort_controllers/JointPositionController
    joint: J_0
    pid: {p: 2000.0, i: 100, d: 500.0}
  joint1_position_controller:
    type: effort_controllers/JointPositionController
    joint: J_1
    pid: {p: 50000.0, i: 100, d: 2000.0}
  joint2_position_controller:
    type: effort_controllers/JointPositionController
    joint: J_2
    pid: {p: 20000.0, i: 50, d: 1000.0}
  joint3_position_controller:
    type: effort_controllers/JointPositionController
    joint: J_3
    pid: {p: 2000.0, i: 50, d: 200.0}
  joint4_position_controller:
    type: effort_controllers/JointPositionController
    joint: J_4
    pid: {p: 700.0, i: 50, d: 70.0}

~~~

First we set the publishing of the joint angles. Then the individual controllers. We will use PID controllers with the
parameters above.

We will also need to modify the end of the URDF file to look like:
~~~
...

    <gazebo>
        <plugin name="gazebo_ros_control" filename="libgazebo_ros_control.so">
            <robotNamespace>/robot2</robotNamespace>
        </plugin>
    </gazebo>
    
    <gazebo>
        <plugin name="joint_state_publisher" filename="libgazebo_ros_joint_state_publisher.so">
            <robotNamespace>/robot2</robotNamespace>
            <jointName>J_0, J_1, J_2, J_3, J_4</jointName>
            <updateRate>50</updateRate>
        </plugin>
    </gazebo>

</robot>
~~~

Let's make a launch file and see the results:
~~~
$ roscd ex06
$ cd launch
$ touch spawn_robot2_w_controllers.launch
~~~

The content should be:

~~~
<?xml version="1.0" encoding="UTF-8"?>
<launch>

  <!-- Robot model -->
  <param name="robot_description" command="$(find xacro)/xacro '$(find ex06)/urdf/robot2_final.xacro'" />
  <arg name="x" default="0"/>
  <arg name="y" default="0"/>
  <arg name="z" default="0.25"/>

  <!-- Launch Gazebo World -->
  <include file="$(find gazebo_ros)/launch/empty_world.launch">
    <arg name="use_sim_time" value="true"/>
    <arg name="debug" value="false"/>
    <arg name="gui" value="true" />
  </include>

  <!-- Spawn My Robot -->
  <node name="urdf_spawner" pkg="gazebo_ros" type="spawn_model" respawn="false" output="screen" 
        args="-urdf -param robot_description -model robot2 
              -x $(arg x) -y $(arg y) -z $(arg z)"/>


  <node name="rviz" pkg="rviz" type="rviz" args="-d $(find ex06)/rviz/config.rviz" />

        
  <!-- Joint state publisher is not needed, because joint states are published by Gazebo -->

  <!-- Send robot states to tf -->
  <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher" respawn="false" output="screen">
    <remap from="joint_states" to="/robot2/joint_states" />
  </node>

  <rosparam file ="$(find ex06)/config/joints.yaml"/>
  <node name= "controller_spawner" pkg= "controller_manager" type="controller_manager" ns="/robot2" output="screen" respawn="false" args="spawn joint0_position_controller joint1_position_controller joint2_position_controller joint3_position_controller joint4_position_controller"/>

</launch>
~~~

Now if everything is fine then we can see that the robot is not collapsing thanks to the actuators in the simulation:

![](pics/ex06_rviz.png)

![](pics/ex06_Gazebo3.png)

We will get two warnings:
1. "The root link base_link has an inertia specified in the URDF, but KDL does not support a root link with an inertia.  
As a workaround, you can add an extra dummy link to your URDF."
2. Deprecated syntax, please prepend 'hardware_interface/' to 'EffortJointInterface' within the <hardwareInterface> 
tag in joint 'J_XXX'.

Now these are not too serious problems so don't panic.

### Moving the robot with the controllers

Now that we have controlled actuators, let's play with the robot a little. First we will need a package that can control
trajectories and after we wil need a new description. Let's name it `joints2.yaml`:

~~~
$ sudo apt-get install ros-noetic-joint-trajectory-controller
$ roscd ex06
$ cd config
$ touch joints2.yaml
~~~

The content:
~~~
robot2:

  joint_state_controller:
    type: joint_state_controller/JointStateController
    publish_rate: 50

  arm_controller:
    type: "position_controllers/JointTrajectoryController"
    joints:
      - J_0
      - J_1
      - J_2
      - J_3
      - J_4

    constraints:
      goal_time: 0.6

    state_publish_rate: 25
~~~

We also need to modify the `links_joints.xacro` to use the new kind of controllers. Change the transmission tag of the
joint macro to the following:

~~~
...
 <transmission name="trans_${name}">
    <type>transmission_interface/SimpleTransmission</type>
    <joint name="${name}">
      <hardwareInterface>hardware_interface/PositionJointInterface</hardwareInterface>
    </joint>
    <actuator name="motor_${name}">
      <mechanicalReduction>1</mechanicalReduction>
      <hardwareInterface>hardware_interface/PositionJointInterface</hardwareInterface>
    </actuator>
  </transmission>
  </xacro:macro>
~~~

Optionally we can modify our URDF file as well with a dummy link-joint pair before the `base_link` to correct the error
of the KDL like this:

~~~
...
  <link name="base_footprint"></link>

  <joint name="base_footprint_joint" type="fixed">
    <origin xyz="0 0 0" rpy="0 0 0" />
    <parent link="base_footprint"/>
    <child link="base_link" />
  </joint>
...
~~~

We have now an extra link that is a point in the space and a fixed link that connects it to the base of our robot.

We make a new launch file called `spawn_robot2_w_controllers2.launcg`, and when we launch it:

~~~
<?xml version="1.0" encoding="UTF-8"?>
<launch>

  <!-- Robot model -->
  <param name="robot_description" command="$(find xacro)/xacro '$(find ex06)/urdf/robot2_final_cit.xacro'" />
  <arg name="x" default="0"/>
  <arg name="y" default="0"/>
  <arg name="z" default="0.25"/>

  <!-- Launch Gazebo World -->
  <include file="$(find gazebo_ros)/launch/empty_world.launch">
    <arg name="use_sim_time" value="true"/>
    <arg name="debug" value="false"/>
    <arg name="gui" value="true" />
  </include>

  <!-- Spawn My Robot -->
  <node name="urdf_spawner" pkg="gazebo_ros" type="spawn_model" respawn="false" output="screen" 
        args="-urdf -param robot_description -model robot2 
              -x $(arg x) -y $(arg y) -z $(arg z)"/>


  <node name="rviz" pkg="rviz" type="rviz" args="-d $(find ex06)/rviz/config.rviz" />

  <!-- Send robot states to tf -->
  <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher" respawn="false" output="screen">
    <remap from="joint_states" to="/robot2/joint_states" />
  </node>

  <rosparam file ="$(find ex06)/config/joints2.yaml"/>
  <node name= "controller_spawner" pkg= "controller_manager" type="controller_manager" ns="/robot2" output="screen" respawn="false" args="spawn arm_controller"/>


</launch>
~~~

We install (if we haven't yet) the control interface:
~~~
$ sudo apt-get install ros-noetic-rqt-joint-trajectory-controller
~~~

and we run the controller:
~~~
$ rosrun rqt_joint_trajectory_controller rqt_joint_trajectory_controller
~~~

We choose on the interface the robot, and we click on the start button. Enjoy the control of Your first robot arm model.

![](pics/ex06_Gazebo4.png)

### (Optional) Automatic syntactic check of URDF files

With Xacro we have much simpler descriptions, but sometimes a typo here and there can occur. We can check URDF files
whether they have simpler errors. We will need the `liburdfdom-tools` for that:

~~~
$ sudo apt install liburdfdom-tools
~~~

We will use the `check_urdf`. Unfortunatelly it can only check URDFs so we need to tranlate our Xacro filet to URDFs.
~~~
$ rosrun xacro xacro ~/catkin_ws/src/ex06/urdf/robot2_final_cit.xacro > robot2.urdf
$ check_urdf robot2.urdf

robot name is: robot2_2_full
---------- Successfully Parsed XML ---------------
root Link: base_footprint has 1 child(ren)
    child(1):  base_link
        child(1):  link_01
            child(1):  link_02
                child(1):  link_03
                    child(1):  link_04
                        child(1):  link_05
~~~

Here we can see how the elements are connecting to each other.

### (Optional) Using meshes to make the robot appearance better

With meshes we can use other visual elements then the box/cylinder/globe, and we can make our own design with some kind
of CAD software. Now we will download a simple mesh file that will be replacing the visual appearance of our first link.
The file is a stereolytograph with .stl extension. You can also look at it and download the file from 
[here](https://gitlab.com/aidept_mitsz/ros-for-non-robot-specialists/-/blob/main/additional_files/Link1-v2.stl). You 
will need to move this file into a directory named `meshes` inside the package.

We need to add the following macro to our macros in the `links_joints.xacro` so it enables meshes:
~~~
  <xacro:macro name="m_link_mesh" params="name origin_xyz origin_rpy meshfile meshscale mass ixx ixy ixz iyy iyz izz">
    <link name="${name}">
      <inertial>
        <mass value="${mass}" />
        <origin rpy="${origin_rpy}" xyz="${origin_xyz}" />
        <inertia ixx="${ixx}" ixy="${ixy}" ixz="${ixz}" iyy="${iyy}" iyz="${iyz}" izz="${izz}" />
      </inertial>
      <collision>
        <origin rpy="${origin_rpy}" xyz="${origin_xyz}" />
        <geometry>
          <mesh filename="${meshfile}" scale="${meshscale}"/>
        </geometry>
      </collision>
      <visual>
        <origin rpy="${origin_rpy}" xyz="${origin_xyz}" />
        <geometry>
          <mesh filename="${meshfile}" scale="${meshscale}"/>
        </geometry>
        <material name="light_black"/>
      </visual>
    </link>
  </xacro:macro>
~~~

And modify the URDFs `link_01` to look like the following:

~~~
  <xacro:m_link_mesh      name="link_01"
                          origin_rpy="0 0 0" origin_xyz="0 0 0.2"
                          mass="157.633"
                          ixx="13.235" ixy="0" ixz="0"
                          iyy="13.235" iyz="0"
                          izz="9.655"
                          meshfile="package://ex06/meshes/Link1-v2.stl"
                          meshscale="0.001 0.001 0.001" />
~~~

And we launch it with the previous launch file:

![](pics/ex06_Gazebo5.png)

It is not aligned properly but is has completely different shape.

NOTE: On some cases there is possible that You will have a huge model loaded when using stl files. That is usually
because stl files are given in mm, and we are using metres in ROS. A `scale = "0.001 0.001 0.001"` can solve this 
problem in the mesh tag as used above

This concludes the part of the robot modeling. In the [next lesson](docs/Gazebo) we will see how to work with Gazebo,
and  also we will see a simple navigation task.










