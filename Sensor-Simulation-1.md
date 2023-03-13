We will mount on our simple robot model the following sensors:
- Camera
- IMU (Inertial Measurement Unit)
- GPS

To simulate a sensor in Gazebo we usually need two thing:
1. Have a model included to the URDF file of the robot, which will describe its physical properties.
2. Have a Gazebo plugin that will describe the function of the sensor.

First, we will prepare our package for the current exercise.

## Preparations:

Let's create our package in the `catkin_ws/src`:

~~~
$ cs
$ catkin_create_pkg ex08 roscpp rospy std_msgs
$ cm
~~~

Download the following 
[package](https://gitlab.com/aidept_mitsz/ros-for-non-robot-specialists/-/tree/main/ex08_starter) and copy the 
files/directories from it to our new package.

## Camera

We will add a camera to our robot model and then check it in RViz. For this first we will add the model of the camera
to the URDF of the robot:

Let's open the robot description `DeptAI_bot.xacro` and add the following lines inside  the `robot` tag (for example
after the robot's description):

~~~
  <!-- Camera -->
  <joint type="fixed" name="camera_joint">
    <origin xyz="0.225 0 0.075" rpy="0 0 0"/>
    <child link="camera_link"/>
    <parent link="base_link"/>
    <axis xyz="0 1 0" />
  </joint>

  <link name='camera_link'>
    <pose>0 0 0 0 0 0</pose>
    <inertial>
      <mass value="0.1"/>
      <origin xyz="0 0 0" rpy="0 0 0"/>
      <inertia
          ixx="1e-6" ixy="0" ixz="0"
          iyy="1e-6" iyz="0"
          izz="1e-6"
      />
    </inertial>

    <collision name='collision'>
      <origin xyz="0 0 0" rpy="0 0 0"/> 
      <geometry>
        <box size=".05 .05 .05"/>
      </geometry>
    </collision>

    <visual name='camera_link_visual'>
      <origin xyz="0 0 0" rpy="0 0 0"/>
      <geometry>
        <box size=".05 .05 .05"/>
      </geometry>
    </visual>

  </link>

  <gazebo reference="camera_link">
    <material>Gazebo/Red</material>
  </gazebo>
~~~

So far nothing really special is happening we added our camera as a red, cube to the front of our robot, with a fixed
joint. We can use cameras without transformations in ROS, but it is not recommended because it is impractical in 
practice since the RViz is able to overlay the camera's image according to the transformations. We unfortunately
have some difference between the Gazebo and the Rviz in the transformation. To solve this problem we need to add
an another link to the robot description which will be the `camera_link_optical`. Let's add the following lines as well
to the `DeptAI_bot.xacro` after the camera part inside the `robot` tag:

~~~
  <joint type="fixed" name="camera_optical_joint">
    <origin xyz="0 0 0" rpy="-1.5707 0 -1.5707"/>
    <child link="camera_link_optical"/>
    <parent link="camera_link"/>
  </joint>

  <link name="camera_link_optical">
  </link>
~~~

Let's now see what we got so far. For this purpose we have a premade launch file:
~~~
roslaunch ex08 check_urdf.launch
~~~

We should see the following (or at least something simmilar):

![](pics/ex08_rviz_check.png)

DISCLAIMER: It is possible that someone will se a picture like this above, and someone will also see the robots 
geometrical model as well. This is a bug (the prior) that hasn't been resolved to date.

Now let's move on to the second part of our sensor definition and make the gazebo plugin. Simply just add the following
lines to the `DeptAI_bot.gazebo` files inside the `robot` tag (for example after the robot's description):

~~~
  <!-- Camera -->
  <gazebo reference="camera_link">
    <sensor type="camera" name="camera1">
      <update_rate>30.0</update_rate>
      <visualize>false</visualize>
      <camera name="head">
        <horizontal_fov>1.3962634</horizontal_fov>
        <image>
          <width>640</width>
          <height>480</height>
          <format>R8G8B8</format>
        </image>
        <clip>
          <near>0.1</near>
          <far>25.0</far>
        </clip>
        <noise>
          <type>gaussian</type>
          <!-- Noise is sampled independently per pixel on each frame.
               That pixel's noise value is added to each of its color
               channels, which at that point lie in the range [0,1]. -->
          <mean>0.0</mean>
          <stddev>0.007</stddev>
        </noise>
      </camera>
      <plugin name="camera_controller" filename="libgazebo_ros_camera.so">
        <alwaysOn>true</alwaysOn>
        <updateRate>0.0</updateRate>
        <cameraName>head_camera</cameraName>
        <imageTopicName>image_raw</imageTopicName>
        <cameraInfoTopicName>camera_info</cameraInfoTopicName>
        <frameName>camera_link_optical</frameName>
        <hackBaseline>0.07</hackBaseline>
        <distortionK1>0.0</distortionK1>
        <distortionK2>0.0</distortionK2>
        <distortionK3>0.0</distortionK3>
        <distortionT1>0.0</distortionT1>
        <distortionT2>0.0</distortionT2>
      </plugin>
    </sensor>
  </gazebo>
~~~

Let's see what we have here:
- In the first tag we set our reference to `camera_link` , that was the name of our camera in the urdf
- The type is `camera` and we name our sensor as `camera1`
- We set the rate of the image refresh to 30 Hz
- We set the `visualize` parameter to `false`, this way in gazebo we will not get a small window like projection 
before the robot. (We will try out this in a while.)
- Inside the camera tag we give the name of the camera, we set the horizontal field of view, we set the properties of 
the image (width, height and format).
- We can add also a simulated noise to our sensors.
- We set the topic to send the camera images with the `<cameraName>` and the <imageTopicName> to 
`/head_camera/image_raw`.

and also more...

Let's launch our system (we will launch an RViz node and a Gazebo node):
~~~
$ roslaunch ex08 spawn_robot.launch
~~~
We should see the following in RViz:

![](pics/ex08_rviz_camera.png)

In Gazebo:

![](pics/ex08_Gazebo_cam1.png)

And we can see in the camera window of the RViz the overlay we talked about. This can be useful when using multiple
sensors:

![](pics/ex08_cameraoverlay.png)

Stop all nodes and try to change the visualize tag to true inside the `DeptAI_bot.gazebo`:

~~~
<visualize>true</visualize>
~~~

Now launch our launch file again with the RViz and the Gazebo:

~~~
$ roslaunch ex08 spawn_robot.launch
~~~

![](pics/ex08_Gazebo_cam_visualise.png)

Now we have a little projected window that shows the camera image in Gazebo.

By default ROS sends an unconpressed image stream from the camera with the 
[image transport package](http://wiki.ros.org/image_transport). This means that this process will demand a high
bandwidth. This is unacceptable if we want to process our stream on another device (And this problem will be only 
worse if multiple camera is attached to the robot.). Obviously we need to somehow compress the image stream. The two 
most used package for this is the [compressed image transport](http://wiki.ros.org/compressed_image_transport) and the
[theora image transport](http://wiki.ros.org/theora_image_transport). We will try out the latter. We only need to 
simply install them, and they will be automatically used:

~~~
$ sudo apt-get install ros-noetic-theora-image-transport
~~~

We also can set the parameters of the compression online with the ROS dynamic reconfigure tool:

~~~
rosrun rqt_reconfigure rqt_reconfigure
~~~

![](pics/ex08_reconfigure.png)

## Fisheye camera:

Let's play around with the camera a bit more. Change the cameras description to the following in the gazebo plugin
(`DeptAI_bot.gazebo`):

~~~
  <!-- Camera -->
  <gazebo reference="camera_link">
    <sensor type="wideanglecamera" name="camera1">
      <update_rate>30.0</update_rate>
      <visualize>false</visualize>
      <camera name="head">
        <horizontal_fov>3.141592</horizontal_fov>
        <image>
          <width>640</width>
          <height>480</height>
          <format>R8G8B8</format>
        </image>
        <clip>
          <near>0.1</near>
          <far>25.0</far>
        </clip>
        <noise>
          <type>gaussian</type>
          <!-- Noise is sampled independently per pixel on each frame.
               That pixel's noise value is added to each of its color
               channels, which at that point lie in the range [0,1]. -->
          <mean>0.0</mean>
          <stddev>0.007</stddev>
        </noise>
        <lens>
          <type>custom</type> 
          <custom_function>
          <!-- manually defined mapping function r = c1*f*fun(theta/c2 + c3) More information here: https://en.wikipedia.org/wiki/Fisheye_lens#Mapping_function -->
            <c1>1.0</c1>    <!-- linear scaling -->
            <c2>1.95</c2>   <!-- angle scaling -->
            <f>6</f>        <!-- one more scaling parameter -->
            <fun>tan</fun>  <!-- one of sin,tan,id -->
          </custom_function>
          <!-- if it is set to `true` your horizontal FOV will remain as defined, othervise it depends on lens type and custom function, if there is one -->
          <scale_to_hfov>true</scale_to_hfov>  
          <!-- clip everything that is outside of this angle -->
          <cutoff_angle>2.84488668</cutoff_angle>
          <!-- resolution of the cubemap texture, the highter it is - the sharper is your image -->
          <env_texture_size>512</env_texture_size>
        </lens>
      </camera>
      <plugin name="camera_controller" filename="libgazebo_ros_camera.so">
        <alwaysOn>true</alwaysOn>
        <updateRate>0.0</updateRate>
        <cameraName>head_camera</cameraName>
        <imageTopicName>image_raw</imageTopicName>
        <cameraInfoTopicName>camera_info</cameraInfoTopicName>
        <frameName>camera_link_optical</frameName>
        <hackBaseline>0.07</hackBaseline>
        <distortionK1>0.0</distortionK1>
        <distortionK2>0.0</distortionK2>
        <distortionK3>0.0</distortionK3>
        <distortionT1>0.0</distortionT1>
        <distortionT2>0.0</distortionT2>
      </plugin>
    </sensor>
  </gazebo>
~~~

Here we changed the  type of the camera to `wideanglecamera` and the field of view to `3.141592`. Also, we added a new
tag called `<lens>`.

If we relaunch everything, the image that our camera will stream will look like the following:

![](pics/ex08_fisheye.png)

We modified our camera to simulate a fisheye camera.

## IMU:

The next thing that we will add to our robot is an 
[IMU (Inertial Measurement Unit)](https://en.wikipedia.org/wiki/Inertial_measurement_unit). This unit is usually a 
small, chip-like component of a robot that in most case has builtin accelerometer and gyroscope (both can measure its 
values along three axes). In many case also a 3 axis magnetometer is also added to the unit and sometimes also a 
barometer.

IMUs are mostly used to support the odomerty (measurement of the trajectory made) with some kind of sensor fusion
algorithm. Most modern IMU units are built inside a chip with all the necessary additional components for communication
etc.. The sensors used inside an IMU unit most of the time are based on 
[MEMS](https://en.wikipedia.org/wiki/Microelectromechanical_systems) technology.

There is multiple kind of Gazebo plugin to simulate an IMU. We will use the 
[Hector IMU controller](http://wiki.ros.org/hector_gazebo_plugins) developed by the researchers of TU Darmstadt.

It can be simply installed with the following command:
~~~
$ sudo apt install ros-noetic-hector-gazebo-plugins
~~~

Let's add the IMU to our robot's description (`DeptAI_bot.xacro`) az a new link with a fixed joint:

~~~
  <!-- IMU -->
  <joint name="imu_joint" type="fixed">
    <origin xyz="0 0 0" rpy="0 0 0" />
    <parent link="base_link"/>
    <child link="imu_link" />
  </joint>

  <link name="imu_link">
  </link>
~~~

then add the following plugin to our `DeptAI_bot.gazebo` inside the `robot` tag:

~~~
  <!-- IMU -->
  <gazebo>
    <plugin name="imu_controller" filename="libhector_gazebo_ros_imu.so">
      <robotNamespace>/</robotNamespace>
      <updateRate>50.0</updateRate>
      <bodyName>imu_link</bodyName>
      <topicName>imu/data</topicName>
      <accelOffset>0.0 0.0 0.0</accelOffset>
      <accelDrift>0.005 0.005 0.005</accelDrift>
      <accelGaussianNoise>0.005 0.005 0.005</accelGaussianNoise>
      <rateOffset>0.0 0.0 0.0</rateOffset>
      <rateDrift>0.005 0.005 0.005 </rateDrift>
      <rateGaussianNoise>0.005 0.005 0.005 </rateGaussianNoise>
      <yawDrift>0.005</yawDrift>
      <yawGaussianNoise>0.005</yawGaussianNoise>
    </plugin>
  </gazebo>
~~~

When we relaunch our simulation we should see something like this in the RViz:

![](pics/ex08_IMU.png)

HINT: it is possible that the RViz will ask some plugins as well for the IMU. You can install it with the following
~~~
sudo apt-get install ros-$(rosversion -d)-rviz-imu-plugin
~~~


The big purple arrow is the signal from our IMU. (If we use another method for the simulation, the visualization can 
be made better.) 

And if we add some extra force or torque (if You don't remember how to do it check the 
[Gazebo practice](docs/Gazebo) again) we can see that the arrow bounces. Actually if we are watching carefully we can
see that it is bouncing even without the force/torque added. That's because we enabled some noise in the sensors 
output.

![](pics/ex08_imu2.png)

## GPS:

For adding our GPS sensor we will also use the Hector plugin. Let's add the plugin to our plugins in the 
`DeptAI_bot.gazebo` (this time we will not need to add it to our robot description, we will "attach" the GPS sensor to
the `base_link`):

~~~
  <gazebo>
    <plugin name="gps_controller" filename="libhector_gazebo_ros_gps.so">
      <robotNamespace>/</robotNamespace>
      <updateRate>40</updateRate>
      <bodyName>base_link</bodyName>
      <frameId>base_link</frameId>
      <topicName>navsat/fix</topicName>
      <velocityTopicName>navsat/vel</velocityTopicName>
      <referenceLatitude>47.479049</referenceLatitude>
      <referenceLongitude>19.057787</referenceLongitude>
      <referenceHeading>0</referenceHeading>
      <referenceAltitude>0</referenceAltitude>
      <drift>0.0001 0.0001 0.0001</drift>
    </plugin>
  </gazebo>
~~~

Abot the parameters: [ROS wiki](http://wiki.ros.org/hector_gazebo_plugins#GazeboRosGps)


Let's make this a bit more interesting. In the following we will program a simple behaviour to our robot. Its goal will
be to go through some waypoint.

The robot's behaviour should be the following:

- While we haven't gone throught all the waypoints do the following
  - calculate the error in our orientation and the next goals orientation
    - IF the error is bigger than the threshold: turn around in one place
    - IF the error is less than the threshold: move toward the next goal in a straight line
    - IF we got to the waypoint then set the next waypoint as our goal

The position of our robot is published inside the `navsat/fix` topic which has a `NavSatFix` type. From the `/odom` 
topics we will also need the orientation of our robot to be able to calculate the error of the orientation.

Let's make a script called `gps_wpf.py` in our scripts directory:

~~~
#! /usr/bin/env python3

import math
import rospy
from nav_msgs.msg import Odometry
from sensor_msgs.msg import NavSatFix
from sensor_msgs.msg import Imu
from geometry_msgs.msg import Twist
from tf.transformations import euler_from_quaternion, quaternion_from_euler

def get_rotation (msg):
    global roll, pitch, yaw
    orientation_q = msg.pose.pose.orientation
    orientation_list = [orientation_q.x, orientation_q.y, orientation_q.z, orientation_q.w]
    (roll, pitch, yaw) = euler_from_quaternion (orientation_list)

def get_gps_coordinates(msg):
    global latitude, longitude
    latitude = msg.latitude
    longitude = msg.longitude
    #print(msg.latitude, msg.longitude)

def haversine(lat1, lon1, lat2, lon2):
    # Calculate distance
    R = 6378.137 # Radius of earth in km
    dLat = lat2 * math.pi / 180 - lat1 * math.pi / 180
    dLon = lon2 * math.pi / 180 - lon1 * math.pi / 180
    a = math.sin(dLat/2) * math.sin(dLat/2) + math.cos(lat1 * math.pi / 180) * math.cos(lat2 * math.pi / 180) * math.sin(dLon/2) * math.sin(dLon/2)
    c = 2 * math.atan2(math.sqrt(a), math.sqrt(1-a))
    d = R * c * 1000 # in meters

    # Calculate heading
    y = math.sin(dLon) * math.cos(dLon)
    x = math.cos(lat1 * math.pi / 180) * math.sin(lat2 * math.pi / 180) - math.sin(lat1 * math.pi / 180) * math.cos(lat2 * math.pi / 180) * math.cos(dLon)
    bearing = -math.atan2(y,x)

    return d, bearing

latitude, longitude = 0, 0
roll, pitch, yaw = 0, 0, 0

rospy.init_node('gps_waypoint_follower')

sub_odom = rospy.Subscriber ('/odom', Odometry, get_rotation)
sub_gps = rospy.Subscriber ('/navsat/fix', NavSatFix, get_gps_coordinates)
pub = rospy.Publisher('/cmd_vel', Twist, queue_size=1)

rate = rospy.Rate(10)

rospy.loginfo("GPS waypoint follower node has started!")

# Example waypoints [latitude, longitude]
waypoints = [[47.47908802923231, 19.05774719012997],
             [47.47905809688768, 19.05774697410133],
             [47.47907097650916, 19.05779319890401],
             [47.47907258024465, 19.05782379884820]]

cmd_vel = Twist()
cmd_vel.linear.x = 0
cmd_vel.angular.z = 0

waypointIndex = 0
while not rospy.is_shutdown():
    distance, bearing = haversine(latitude, longitude, waypoints[waypointIndex][0], waypoints[waypointIndex][1])

    # calculate heading error from yaw and bearing
    headingError = bearing - yaw

    rospy.loginfo("Distance: %.3f m, heading error: %.3f rad." % (distance, headingError))
    #rospy.loginfo("Bearing: %.3f rad, yaw: %.3f rad, error: %.3f rad" % (bearing, yaw, headingError))

    # Heading error, threshold is 0.1 rad
    if abs(headingError) > 0.1:
        # Only rotate in place if there is any heading error
        cmd_vel.linear.x = 0

        if headingError < 0:
            cmd_vel.angular.z = -0.3
        else:
            cmd_vel.angular.z = 0.3
    else:
        # Only straight driving, no curves
        cmd_vel.angular.z = 0
        # Distance error, threshold is 0.2m
        if distance > 0.2:
            cmd_vel.linear.x = 0.5
        else:
            cmd_vel.linear.x = 0
            rospy.loginfo("Target waypoint reached!")
            waypointIndex += 1

    pub.publish(cmd_vel)

    if waypointIndex == len(waypoints):
        rospy.loginfo("Last target waypoint reached!")
        break
    else:
        rate.sleep()

import math
import rospy
from nav_msgs.msg import Odometry
from sensor_msgs.msg import NavSatFix
from sensor_msgs.msg import Imu
from geometry_msgs.msg import Twist
from tf.transformations import euler_from_quaternion, quaternion_from_euler

def get_rotation (msg):
    global roll, pitch, yaw
    orientation_q = msg.pose.pose.orientation
    orientation_list = [orientation_q.x, orientation_q.y, orientation_q.z, orientation_q.w]
    (roll, pitch, yaw) = euler_from_quaternion (orientation_list)

def get_gps_coordinates(msg):
    global latitude, longitude
    latitude = msg.latitude
    longitude = msg.longitude
    #print(msg.latitude, msg.longitude)

def haversine(lat1, lon1, lat2, lon2):
    # Calculate distance
    R = 6378.137 # Radius of earth in km
    dLat = lat2 * math.pi / 180 - lat1 * math.pi / 180
    dLon = lon2 * math.pi / 180 - lon1 * math.pi / 180
    a = math.sin(dLat/2) * math.sin(dLat/2) + math.cos(lat1 * math.pi / 180) * math.cos(lat2 * math.pi / 180) * math.sin(dLon/2) * math.sin(dLon/2)
    c = 2 * math.atan2(math.sqrt(a), math.sqrt(1-a))
    d = R * c * 1000 # in meters

    # Calculate heading
    y = math.sin(dLon) * math.cos(dLon)
    x = math.cos(lat1 * math.pi / 180) * math.sin(lat2 * math.pi / 180) - math.sin(lat1 * math.pi / 180) * math.cos(lat2 * math.pi / 180) * math.cos(dLon)
    bearing = -math.atan2(y,x)

    return d, bearing

latitude, longitude = 0, 0
roll, pitch, yaw = 0, 0, 0

rospy.init_node('gps_waypoint_follower')

sub_odom = rospy.Subscriber ('/odom', Odometry, get_rotation)
sub_gps = rospy.Subscriber ('/navsat/fix', NavSatFix, get_gps_coordinates)
pub = rospy.Publisher('/cmd_vel', Twist, queue_size=1)

rate = rospy.Rate(10)

rospy.loginfo("GPS waypoint follower node has started!")

# Example waypoints [latitude, longitude]
waypoints = [[47.47908802923231, 19.05774719012997],
             [47.47905809688768, 19.05774697410133],
             [47.47907097650916, 19.05779319890401],
             [47.47907258024465, 19.05782379884820]]

cmd_vel = Twist()
cmd_vel.linear.x = 0
cmd_vel.angular.z = 0

waypointIndex = 0
while not rospy.is_shutdown():
    distance, bearing = haversine(latitude, longitude, waypoints[waypointIndex][0], waypoints[waypointIndex][1])

    # calculate heading error from yaw and bearing
    headingError = bearing - yaw

    rospy.loginfo("Distance: %.3f m, heading error: %.3f rad." % (distance, headingError))
    #rospy.loginfo("Bearing: %.3f rad, yaw: %.3f rad, error: %.3f rad" % (bearing, yaw, headingError))

    # Heading error, threshold is 0.1 rad
    if abs(headingError) > 0.1:
        # Only rotate in place if there is any heading error
        cmd_vel.linear.x = 0

        if headingError < 0:
            cmd_vel.angular.z = -0.3
        else:
            cmd_vel.angular.z = 0.3
    else:
        # Only straight driving, no curves
        cmd_vel.angular.z = 0
        # Distance error, threshold is 0.2m
        if distance > 0.2:
            cmd_vel.linear.x = 0.5
        else:
            cmd_vel.linear.x = 0
            rospy.loginfo("Target waypoint reached!")
            waypointIndex += 1

    pub.publish(cmd_vel)

    if waypointIndex == len(waypoints):
        rospy.loginfo("Last target waypoint reached!")
        break
    else:
        rate.sleep()
~~~

It should walk through the following waypoint:
~~~
waypoints = [[47.47908802923231, 19.05774719012997],
             [47.47905809688768, 19.05774697410133],
             [47.47907097650916, 19.05779319890401],
             [47.47907258024465, 19.05782379884820]]
~~~

Start the simulation again and in another terminal start the node as well:

~~~
[Terminal 2]: $ roslaunch ex08 spawn_robot.launch
[Terminal 3]: $ rosrun ex08 gps_wpf.py
~~~

Is this the case? Well not exactly. The robot goes to the first waypoint correctly, but then it stuck in a point and it
is constantly trying to correct its error of orientation by oscillating little back-and-forth. But why? the code is 
correct, then what goes wrong?

Well, this is where the math comes in to help us (or to make our life hell). The problem with the second waypoint is
that it has nearly the same longitude, which means that the robot should move to the "left". The conversion to Euler
angles has a range of [-pi, pi] in radians, this means that is has a disruption at 180 degrees. This way it is hard to
make a controller for such issue. We could solve this with quaternions, but for now let's solve this problem the
easiest way by adding the following lines to the calculation of the `headingError` in our code:

~~~
    # calculate heading error from yaw and bearing
    headingError = bearing - yaw
    if headingError > math.pi:
        headingError = headingError - (2 * math.pi) 
    if headingError < -math.pi:
        headingError = headingError + (2 * math.pi)
~~~

And finally. When we restart our system it is working as we would expect.

In the [next practice](docs/Sensor-Simulation-2) we will learn how to add lidar to our system, and we will make a 
simple control with machine vision using openCV.






















