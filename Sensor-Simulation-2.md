
We will further extend this knowledge by adding 2 kinds ofdar (2D and 3D) to our robot, RGBD camera
and at the end we will make another controller that this time will use our camera's image stream to find its goal.

## Prerequisites

Not much needed. We simply continue with the `ex08` package, we only need to set back our plugins so it will use the
original camera (in `DepAI_bot.gazebo` change the camera plugin to the following):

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

## Lidar

LIDAR stands for LIght Detection And Ranging.

To better understand what is a LIDAR first, we should understand what a range finder is. A range finder is usually some 
kind of sensor (mostly using ultrasound or some kind of light emission like laser beams) that can measure the distance
of the sensor to a surface that the sensor is pointing at. Most of the time the sensors ar using time-of-flight (TOF)
principle to calculate the distance. The idea of TOF is very simple, if we know the speed of our signal (typically the
speed of light or the speed of sound) in the space that it is moving in (mostly air) then we can calculate the
distance by simply multiplying the time measured, between the release of the signal and the capture of it, with the 
speed of the signal.

If we would like to describe a LIDAR simply we would say that a LIDAR is simply a range finder that can be rotated
somehow and with a certain resolution provide a vector of the ranges measured. It is usually using laser range finders
that are attached to a mechanism that can rotate the sensor in a predefined way. For more information see the following
[wiki page](https://en.wikipedia.org/wiki/Lidar). There are 2D (planar) and 3D LIDARs. Let's try them.

## 2D Lidar

First let's add the physical description of the lidar to our robot description (`DeptAI_bot.xacro`) inside the `robot` 
tag:

~~~
  <!-- Lidar -->
  <joint type="fixed" name="scan_joint">
    <origin xyz="0.0 0 0.15" rpy="0 0 0"/>
    <child link="scan_link"/>
    <parent link="base_link"/>
    <axis xyz="0 1 0" rpy="0 0 0"/>
  </joint>

  <link name='scan_link'>
    <inertial>
      <mass value="1e-5"/>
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
        <box size=".1 .1 .1"/>
      </geometry>
    </collision>

    <visual name='scan_link_visual'>
      <origin xyz="0 0 0" rpy="0 0 0"/>
      <geometry>
        <mesh filename = "package://ex08/meshes/lidar.dae"/>
      </geometry>
    </visual>

  </link>
~~~

And add the Gazebo plugin to our plugin definition (`DeptAI_bot.gazebo`) inside the robot tag:

~~~
  <!-- Lidar -->
  <gazebo reference="scan_link">
    <sensor type="ray" name="scan_sensor">
      <pose>0 0 0 0 0 0</pose>
      <visualize>true</visualize>
      <update_rate>40</update_rate>
      <ray>
        <scan>
          <horizontal>
            <samples>720</samples>
            <!--(max_angle-min_angle)/samples * resolution -->
            <resolution>1</resolution>
            <min_angle>-3.14156</min_angle>
            <max_angle>3.14156</max_angle>
          </horizontal>
        </scan>
        <range>
          <min>0.10</min>
          <max>10.0</max>
          <resolution>0.01</resolution>
        </range>
        <noise>
          <type>gaussian</type>
          <!-- Noise parameters based on published spec for Hokuyo laser
               achieving "+-30mm" accuracy at range < 10m.  A mean of 0.0m and
               stddev of 0.01m will put 99.7% of samples within 0.03m of the true
               reading. -->
          <mean>0.0</mean>
          <stddev>0.01</stddev>
        </noise>
      </ray>
      <plugin name="gazebo_ros_head_hokuyo_controller" filename="libgazebo_ros_laser.so">
        <topicName>/scan</topicName>
        <frameName>scan_link</frameName>
      </plugin>
    </sensor>
  </gazebo>
~~~

We set the resolution to 0.5 degrees with the max and min angle tags (will give a measurement in 360 degrees) and the
`samples` tag (will give the number of samples in the measurement range) which is 720 (360 degree / 720 sample = 0.5 
degrees/sample).

Let's try out the simulation:

~~~
$ roslaunch ex09 spawn_robot.launch
~~~
We should see the "lines" that are made out of measurement points of the LIDAR in RViz (and also in our camera image
the measurement of the LIDAR):

![](pics/ex09_LIDAR1_RViz.png)

and the LIDARs beam in the Gazebo:

![](pics/ex09_LIDAR1_Gazebo.png)

## 3D Lidar

So far we tried out the 2D version of the LIDAR now let's upgrade our gear with a 3D version. One such version is the 
Velodyne VLP16 and it hsa a complete support for ROS and Gazebo, we only need to install the `Velodyne Gazebo Plugins`
package ([documentation](https://bitbucket.org/DataspeedInc/velodyne_simulator/src/master/))

Let's install the package:

~~~
$ sudo apt install ros-noetic-velodyne-gazebo-plugins
~~~

In our URDF let's change our lidar's description to the following (`DeptAI_bot.xacro`):

~~~
  <!-- Velodyne Lidar -->
  <joint type="fixed" name="velodyne_joint">
    <origin xyz="0.0 0 0.10" rpy="0 0 0"/>
    <child link="velodyne_link"/>
    <parent link="base_link"/>
    <axis xyz="0 1 0" rpy="0 0 0"/>
  </joint>

  <link name='velodyne_link'>
    <inertial>
      <mass value="1e-5"/>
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
        <box size=".1 .1 .1"/>
      </geometry>
    </collision>

    <visual name='velodyne_link_visual'>
      <origin xyz="0 0 0" rpy="0 0 0"/>
      <geometry>
        <mesh filename = "package://ex08/meshes/vlp16.dae"/>
      </geometry>
    </visual>

  </link>
~~~

Also change the plugin in the Gazebo plugin descriptions (`DeptAI_bot.gazebo`):

~~~
  <!-- Velodyne Lidar -->
  <gazebo reference="velodyne_link">
    <sensor type="ray" name="VLP16">
      <pose>0 0 0 0 0 0</pose>
      <visualize>true</visualize>
      <update_rate>10</update_rate>
      <ray>
        <scan>
          <horizontal>
            <samples>1875</samples>
            <resolution>1</resolution>
            <min_angle>-3.14156</min_angle>
            <max_angle>3.14156</max_angle>
          </horizontal>
          <vertical>
            <samples>16</samples>
            <resolution>1</resolution>
            <min_angle>-0.2618</min_angle>
            <max_angle>0.2618</max_angle>
          </vertical>
        </scan>
        <range>
          <min>0.3</min>
          <max>130.0</max>
          <resolution>0.001</resolution>
        </range>
        <noise>
          <type>gaussian</type>
          <mean>0.0</mean>
          <stddev>0.0</stddev>
        </noise>
      </ray>
      <plugin name="gazebo_ros_laser_controller" filename="libgazebo_ros_velodyne_laser.so">
        <topicName>velodyne_points</topicName>
        <frameName>velodyne_link</frameName>
        <min_range>0.9</min_range>
        <max_range>130.0</max_range>
        <gaussianNoise>0.008</gaussianNoise>
      </plugin>
    </sensor>
  </gazebo>
~~~

(we set the parameters to be the same as the original VLP-16's parameters: 
[params](https://bitbucket.org/DataspeedInc/velodyne_simulator/src/master/velodyne_description/urdf/VLP-16.urdf.xacro))

Let's spawn our robot:

~~~
$ roslaunch ex08 spawn_robot.launch
~~~
In RViz:

![](pics/ex09_LIDAR2_RViz.png)

(here the lines are coloured along the z axis which is perpendicular to the floors plane)

On the camera image:

![](pics/ex09_LIDAR2_cam.png)

In gazebo:

![](pics/ex09_LIDAR2_Gazebo.png)

## RGBD Camera

The last sensor for our course to try will be an RGBD camera. An RGBD camera is simply a camera (RGB) with an extra
output to a pixel-wise distance measurement (One commonly known RGBD camera use-case is the XBOX Kinect).

Before we start our modifications let's remove the not necessary plugins and sensor definitions for the better 
transparency and lesser computational power use. Let's remove the LIDAR and the GPS parts.

Now let's change our camera definition to the following in our gazebo definitions:

~~~
  <!-- RGBD camera -->
  <gazebo reference="camera_link">
    <sensor type="depth" name="camera2">
      <always_on>1</always_on>
      <update_rate>20.0</update_rate>
      <visualize>false</visualize>             
      <camera>
        <horizontal_fov>1.047</horizontal_fov>  
        <image>
          <width>640</width>
          <height>480</height>
          <format>B8G8R8</format>
        </image>
        <clip>
          <near>0.5</near>
          <far>10.0</far>
        </clip>
      </camera>
      <plugin name="camera_controller" filename="libgazebo_ros_openni_kinect.so">
        <baseline>0.2</baseline>
        <alwaysOn>true</alwaysOn>
        <updateRate>0.0</updateRate>
        <cameraName>depth_camera</cameraName>
        <frameName>camera_link_optical</frameName>                   
        <imageTopicName>rgb/image_raw</imageTopicName>
        <depthImageTopicName>depth/image_raw</depthImageTopicName>
        <pointCloudTopicName>depth/points</pointCloudTopicName>
        <cameraInfoTopicName>rgb/camera_info</cameraInfoTopicName>              
        <depthImageCameraInfoTopicName>depth/camera_info</depthImageCameraInfoTopicName>            
        <pointCloudCutoff>0.5</pointCloudCutoff>
        <pointCloudCutoffMax>10.0</pointCloudCutoffMax>
        <hackBaseline>0.0</hackBaseline>
        <distortionK1>0.0</distortionK1>
        <distortionK2>0.0</distortionK2>
        <distortionK3>0.0</distortionK3>
        <distortionT1>0.0</distortionT1>
        <distortionT2>0.0</distortionT2>
        <CxPrime>0.0</CxPrime>
        <Cx>0.0</Cx>
        <Cy>0.0</Cy>
        <focalLength>0.0</focalLength>
      </plugin>
    </sensor>
  </gazebo>
~~~

After we relaunch our system with:

~~~
$ roslaunch ex08 spawn_robot.launch
~~~

In RViz:

![](pics/ex09_RGBDcam.png)

Camera image

![](pics/ex09_RGBD_camimage.png)

## Using OpenCV for searching object

Finally, we will make a ball chaser control. The goal will be here to make a robot to move so that a red ball will
be in the middle of its camera image. If there is no red ball on the image then do nothing.

We will need to modify our camera plugin definition (gazebo) to the original one:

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

If there is not installed then we also will need to install OpenCV:

~~~
$ pip install opencv-python
~~~

We also need to make a script for our controller. Let's call it `ballchaser.py` (in scripts folder):

~~~
$ touch ballchaser.py
$ chmod +x balchaser.py
$ dos2unix ballchaser.py
~~~

The content of the node should be:

~~~
#!/usr/bin/env python3

import cv2
from cv_bridge import CvBridge, CvBridgeError
from sensor_msgs.msg import Image, CompressedImage
from geometry_msgs.msg import Twist
import rospy

try:
    from queue import Queue
except ImportError:
    from Queue import Queue
import threading
import numpy as np


class BufferQueue(Queue):
    """Slight modification of the standard Queue that discards the oldest item
    when adding an item and the queue is full.
    """

    def put(self, item, *args, **kwargs):
        # The base implementation, for reference:
        # https://github.com/python/cpython/blob/2.7/Lib/Queue.py#L107
        # https://github.com/python/cpython/blob/3.8/Lib/queue.py#L121
        with self.mutex:
            if self.maxsize > 0 and self._qsize() == self.maxsize:
                self._get()
            self._put(item)
            self.unfinished_tasks += 1
            self.not_empty.notify()


class cvThread(threading.Thread):
    """
    Thread that displays and processes the current image
    It is its own thread so that all display can be done
    in one thread to overcome imshow limitations and
    https://github.com/ros-perception/image_pipeline/issues/85
    """

    def __init__(self, queue):
        threading.Thread.__init__(self)
        self.queue = queue
        self.image = None

        # Initialize published Twist message
        self.cmd_vel = Twist()
        self.cmd_vel.linear.x = 0
        self.cmd_vel.angular.z = 0

    def run(self):
        # Create a single OpenCV window
        cv2.namedWindow("frame", cv2.WINDOW_NORMAL)
        cv2.resizeWindow("frame", 800, 600)

        while True:
            self.image = self.queue.get()

            # Process the current image
            mask, contour, crosshair = self.processImage(self.image)

            # Add processed images as small images on top of main image
            result = self.addSmallPictures(self.image, [mask, contour, crosshair])
            cv2.imshow("frame", result)

            # Check for 'q' key to exit
            k = cv2.waitKey(6) & 0xFF
            if k in [27, ord('q')]:
                rospy.signal_shutdown('Quit')

    def processImage(self, img):

        rows, cols = img.shape[:2]

        R, G, B = self.convert2rgb(img)

        redMask = self.thresholdBinary(R, (220, 255))
        stackedMask = np.dstack((redMask, redMask, redMask))
        contourMask = stackedMask.copy()
        crosshairMask = stackedMask.copy()

        # return value of findContours depends on OpenCV version
        (contours, hierarchy) = cv2.findContours(redMask.copy(), 1, cv2.CHAIN_APPROX_NONE)

        # Find the biggest contour (if detected)
        if len(contours) > 0:

            c = max(contours, key=cv2.contourArea)
            M = cv2.moments(c)

            # Make sure that "m00" won't cause ZeroDivisionError: float division by zero
            if M["m00"] != 0:
                cx = int(M["m10"] / M["m00"])
                cy = int(M["m01"] / M["m00"])
            else:
                cx, cy = 0, 0

            # Show contour and centroid
            cv2.drawContours(contourMask, contours, -1, (0, 255, 0), 10)
            cv2.circle(contourMask, (cx, cy), 5, (0, 255, 0), -1)

            # Show crosshair and difference from middle point
            cv2.line(crosshairMask, (cx, 0), (cx, rows), (0, 0, 255), 10)
            cv2.line(crosshairMask, (0, cy), (cols, cy), (0, 0, 255), 10)
            cv2.line(crosshairMask, (int(cols / 2), 0), (int(cols / 2), rows), (255, 0, 0), 10)

            # Chase the ball
            # print(abs(cols - cx), cx, cols)
            if abs(cols / 2 - cx) > 20:
                self.cmd_vel.linear.x = 0
                if cols / 2 > cx:
                    self.cmd_vel.angular.z = 0.2
                else:
                    self.cmd_vel.angular.z = -0.2

            else:
                self.cmd_vel.linear.x = 0.2
                self.cmd_vel.angular.z = 0

        else:
            self.cmd_vel.linear.x = 0
            self.cmd_vel.angular.z = 0

        # Publish cmd_vel
        pub.publish(self.cmd_vel)

        # Return processed frames
        return redMask, contourMask, crosshairMask

    # Convert to RGB channels
    def convert2rgb(self, img):
        R = img[:, :, 2]
        G = img[:, :, 1]
        B = img[:, :, 0]

        return R, G, B

    # Apply threshold and result a binary image
    def thresholdBinary(self, img, thresh=(200, 255)):
        binary = np.zeros_like(img)
        binary[(img >= thresh[0]) & (img <= thresh[1])] = 1

        return binary * 255

    # Add small images to the top row of the main image
    def addSmallPictures(self, img, small_images, size=(160, 120)):
        '''
        :param img: main image
        :param small_images: array of small images
        :param size: size of small images
        :return: overlayed image
        '''

        x_base_offset = 40
        y_base_offset = 10

        x_offset = x_base_offset
        y_offset = y_base_offset

        for small in small_images:
            small = cv2.resize(small, size)
            if len(small.shape) == 2:
                small = np.dstack((small, small, small))

            img[y_offset: y_offset + size[1], x_offset: x_offset + size[0]] = small

            x_offset += size[0] + x_base_offset

        return img


def queueMonocular(msg):
    try:
        # Convert your ROS Image message to OpenCV2
        cv2Img = bridge.imgmsg_to_cv2(msg, desired_encoding="bgr8")
    except CvBridgeError as e:
        print(e)
    else:
        qMono.put(cv2Img)


print("OpenCV version: %s" % cv2.__version__)

queueSize = 1
qMono = BufferQueue(queueSize)

cvThreadHandle = cvThread(qMono)
cvThreadHandle.setDaemon(True)
cvThreadHandle.start()

bridge = CvBridge()

rospy.init_node('ball_chaser')
# Define your image topic
image_topic = "/head_camera/image_raw"
# Set up your subscriber and define its callback
rospy.Subscriber(image_topic, Image, queueMonocular)

pub = rospy.Publisher('/cmd_vel', Twist, queue_size=1)
# Spin until Ctrl+C
rospy.spin()
~~~

Let's try out:

~~~
[Terminal 2]: $ roslaunch ex08 spawn_robot.launch
[Terminal 3]: $ rosrun ex08 ballchaser.py
~~~

We should see the following:

![](pics/ex09_controller1.png)

Let's add a red ball by clicking the ball like it is shown on the following image:

![](pics/ex09_addball.png)

If we drag and drop the ball so the camera will see it, but it will not be centered, then the robot will turn and 
move so to get the ball in position. If we move and drop it again then the robot will turn and move again.

![](pics/ex09_chaser1.png)

![](pics/ex09_chaser2.png)


Hope You had fun and learned a lot during our course. Thank You for working trough this material.










