
## Turtlesim

We will mainly use a package called `turtlesim`. For the first impression it can look a bit easy, but
this way we can learn more about the communication between nodes. Here You can find a 
[detailed description fo the package](http://wiki.ros.org/turtlesim)

First let's examine the package, where can it be found:
~~~
$ roscd turtlesim
~~~
The system automatically moves us to the folder: `/opt/ros/noetic/share/turtlesim`. Let's see the content of the 
directory:
~~~
$ ls
~~~
We've got the following list: <b>cmake  images  msg  package.xml  srv</b>

Here in the `msg` directory can be found the descriptions of the messages that the node is using and in the `srv` 
directory the services. We also can look at the dependencies in the `package.xml`.

Let's run our first turtlesim node. Remember, we need a running `roscore`. Also, it is good practice if we give a name to
our pet. Let's call our first turtle `TurtleBob`.
~~~
[Terminal 1]: $ roscore
[Terminal 2]: $ rosrun turtlesim turtlesim_node __name:=TurtleBob
~~~
![](pics/ex02_turtlebob1.png)

We have our first turtle spawn at the middle of our simulation space (in the second INFO message plotted we can see the
coordinates). The spawn turtle may differ in look. Now this is all good, but no play. We have a remotely controlled
turtle, just we are missing the controller. Luckily the package has simple controller a node called `turtle_teleop_key`.
~~~
[Terminal 3]: $ rosrun turtlesim turtle_teleop_key
~~~
![](pics/ex02_teleopkey.png)

As the instructions said we can use the arrows to control the movement of the turtle. After we got enough of the play
let's move on.

### Examining our system

We have a working system, now let's examine the properties and connections in it as we learned in the
previous lecture. First let's list the active nodes and then the active topics:
~~~
[Terminal 4]: $ rosnode list

/TurtleBob
/rosout
/teleop_turtle
~~~
~~~
[Terminal 4]: $ rostopic list -v

Published topics:
 * /rosout_agg [rosgraph_msgs/Log] 1 publisher
 * /rosout [rosgraph_msgs/Log] 2 publishers
 * /turtle1/pose [turtlesim/Pose] 1 publisher
 * /turtle1/color_sensor [turtlesim/Color] 1 publisher
 * /turtle1/cmd_vel [geometry_msgs/Twist] 1 publisher

Subscribed topics:
 * /rosout [rosgraph_msgs/Log] 1 subscriber
 * /turtle1/cmd_vel [geometry_msgs/Twist] 1 subscriber
~~~

We see that we have three nodes, 5 topics from which three is corresponding to the turtlesim, finally we see that
two topic has subscriptions, from which the `/turtle/cmd_vel` is used during the control. Now let's examine more the
two nodes that we started:
~~~
[Terminal 4]: $ rosnode info TurtleBob

Node [/TurtleBob]
Publications:
 * /rosout [rosgraph_msgs/Log]
 * /turtle1/color_sensor [turtlesim/Color]
 * /turtle1/pose [turtlesim/Pose]

Subscriptions:
 * /turtle1/cmd_vel [geometry_msgs/Twist]

Services:
 * /TurtleBob/get_loggers
 * /TurtleBob/set_logger_level
 * /clear
 * /kill
 * /reset
 * /spawn
 * /turtle1/set_pen
 * /turtle1/teleport_absolute
 * /turtle1/teleport_relative


contacting node http://YOURPCID:PORT/ ...
Pid: 225
Connections:
 * topic: /rosout
    * to: /rosout
    * direction: outbound (CODE - IP:PORT) [17]
    * transport: TCPROS
 * topic: /turtle1/cmd_vel
    * to: /teleop_turtle (http://YOURPCID:PORT/)
    * direction: inbound (CODE - YOURPCID:PORT) [19]
    * transport: TCPROS
~~~
~~~
[Terminal 4]: $ rosnode info teleop_turtle

Node [/teleop_turtle]
Publications:
 * /rosout [rosgraph_msgs/Log]
 * /turtle1/cmd_vel [geometry_msgs/Twist]

Subscriptions: None

Services:
 * /teleop_turtle/get_loggers
 * /teleop_turtle/set_logger_level


contacting node http://YOURPCID:PORT/ ...
Pid: 343
Connections:
 * topic: /rosout
    * to: /rosout
    * direction: outbound (CODE - IP:PORT) [12]
    * transport: TCPROS
 * topic: /turtle1/cmd_vel
    * to: /TurtleBob
    * direction: outbound (CODE - YOURPCID:PORT) [10]
    * transport: TCPROS
~~~

This way we know now that the `TurtleBob` node is publishing that to the `/turtle1/color_sensor` and to the 
`/turtle1/pose` and it is subscribed to the `/turtle1/cmd_vel`. We can also see some services and other information 
about the node. The `teleop_turtle` node is publishing to the `/turtle1/cmd_vel` and is subscribed to no topics. We 
have learned another method to get most of this information visually:
~~~
[Terminal 4]: $ rqt_graph
~~~
![](pics/ex02_sysan4.png)

Here we can see that one active topic that is in use. Now let's see the ping of the `TurtleBob` node.
~~~
[Terminal 4]: $ rosnode ping TurtleBob
~~~
![](pics/ex02_sysan5.png)

### The communication of TurtleBob

Now let's examine the system's communication with topics. For a quick recap see the image below:
![](pics/topic.png)


First by listing the active topics:

~~~
[Terminal 4]: $ rostopic list

/rosout
/rosout_agg
/turtle1/cmd_vel
/turtle1/color_sensor
/turtle1/pose
~~~

We can see that we have three topics that logically is connected to our system (or at least it hints from the topic
name):
- /turtle1/cmd_vel
- /turtle1/color_sensor
- /turtle1/pose

For us now the `cmd_vel` and the `pose` will be interesting. The latter has currently no subscribers only one publisher
which is the turtle itself, this topic posts the pose (coordinates and orientation) of the turtle. (Check this 
statement with the already known command from the [last lesson](docs/Basic-Examinations)).  This is logical because we 
currently only control the movement of the turtle, this way we are ignoring the feedback from him, we only give 
commands to him.

`cmd_vel` has both one publisher (turtle_teleop_key as teleop_turtle) and one subscriber (TurtleBob). (Check this 
statement with the already known command from the [last lesson](docs/Basic-Examinations)).

Now let's see what is currently posted on these topics (move the turtle with teleop after entering the commands):
~~~
$ rostopic echo /turtle1/pose -c
~~~
then
~~~
$ rostopic echo /turtle1/cmd_vel -c
~~~
What are the results? For the `pose` topic there is a constant posting but on the `cmd_vel` there is only new posted 
data when a key is pressed and thus a command is sent to the turtle.

![](pics/ex02_echo_cmd_pose.png)

The posted data are sent to a topic by messages. Let's examine the type of the messages of `cmd_vel`:

~~~
$ rostopic type /turtle1/cmd_vel

geometry_msgs/Twist
~~~
and then
~~~
$ rosmsg show geometry_msgs/Twist

geometry_msgs/Vector3 linear
  float64 x
  float64 y
  float64 z
geometry_msgs/Vector3 angular
  float64 x
  float64 y
  float64 z
~~~

The type of the messages are `geometry_msgs/Twist` which consists of two vectors a `linear` and an `angular` with both
having three float values. Now that we know this let's send a message to the turtlebot. We will publish to the topic a
command that moves and turns the turtle at the same time:

~~~
$ rostopic pub -1 /turtle1/cmd_vel geometry_msgs/Twist -- '[2.0, 0.0, 0.0]' '[0.0, 0.0, 1.8]'
~~~

![](pics/ex02_msg_sent.png)

For the better understanding let's see what kind of parts has the command:
`-1` -this means that we are sending the message in <i>once mode</i> (there is also `-r` and more modes)
`/turtle1/cmd_vel` - is the topic we are publishing on
`geometry_msgs/Twist` - is the type of the message
`--` is a separator , this let's know the option parser that the following arguments are not optional
`'[2.0, 0.0, 0.0]' '[0.0, 0.0, 1.8]'` - the content of the message in YAML syntax

More detailed description is available in the [documentation of rostopic commands](http://wiki.ros.org/rostopic).

Now let's reach a circular movement for the turtle:
~~~
$ rostopic pub /turtle1/cmd_vel geometry_msgs/Twist -r 1 -- '[2.0, 0.0, 0.0]' '[0.0, 0.0, -1.8]'
~~~

![](pics/ex02_turtlecircular.png)

With `rqt_graph` we can see, that now two publisher is publishing to the `cmd_vel`.

![](pics/ex02_rqt_turtle.png)

An another great way to the content of a message is to plot it. Let's plot the coordinates of the turtle:

~~~
$ rqt_plot
~~~

When the window is opened, add the following two topic names to the field and press the `+` sign `/turtle/pose/x` 
and `/turtle/pose/y`.

![](pics/ex02_rqt_plot.png)

Now we have a "real-time" plotting of the coordinates of the turtle

### ROS Services of TurtleBob

So far we used a topic based communication. Now we will examine the services of the turtlesim. To remember what a service
is see the following already known picture:
![](pics/service.png)

First we list the availabe services (teleop_key and TurtleBob is active):
~~~
$ rosservice list

/TurtleBob/get_loggers
/TurtleBob/set_logger_level
/clear
/kill
/reset
/rosout/get_loggers
/rosout/set_logger_level
/spawn
/teleop_turtle/get_loggers
/teleop_turtle/set_logger_level
/turtle1/set_pen
/turtle1/teleport_absolute
/turtle1/teleport_relative
~~~

So far we have much of an abstract painting on the turtlesim background. The service clear seems to be a good choice to
clean up the background. First let's see whether it needs an argument or not.
~~~~
$ rosservice type /clear

std_srvs/Empty
~~~~
The answer is `std_srvs/Empty`. Great so it has no argument. We will call it (if the circling command is still active
then just kill it):
~~~
$ rosservice call /clear
~~~
Now our background is cleared. Now let's examine the `/spawn` service:
~~~
$ rosservice type /spawn | rossrv show

float32 x
float32 y
float32 theta
string name
---
string name
~~~

This service will spawn a new turtle. We can give as arguments the turtles position and orientation and optionally it's
name. Let's do this way:
~~~
$ rosservice call /spawn 2 2 0.2 "TurtleAlice"
~~~
![](pics/ex02_twoturtles.png)

Now we haw two turtles TurtleBob and TurtleAlice.

### ROS parameters

As the [documentation](http://wiki.ros.org/Parameter%20Server) states: "A parameter server is a shared, multi-variate 
dictionary that is accessible via network APIs. Nodes use this server to store and retrieve parameters at runtime. As 
it is not designed for high-performance, it is best used for static, non-binary data such as configuration parameters.
It is meant to be globally viewable so that tools can easily inspect the configuration state of the system and modify 
if necessary."

Let's examine the parameters used currently:
~~~
$ rosparam list

/TurtleBob/background_b
/TurtleBob/background_g
/TurtleBob/background_r
/rosdistro
/roslaunch/uris/host_HOSTIP_and_PORT
/rosversion
/run_id
~~~

We have here three parameter for the background. Let's get the value of the `background_g` and then reset to a different
value:
~~~
$ rosparam get /TurtleBob/background_g

86
~~~

~~~
$ rosparam set /TurtleBob/background_r 150
~~~

Nothing has changed. Although if we try to get the value it is set it gives us the 150. Let's call a `/clear` so the
changes can be applied:
~~~
$ rosservice call /clear
~~~

![](pics/ex02_changedparam.png)

Now we have a lighter blue background.

With the following, we can get all parameters available:
~~~
$ rosparam get /

TurtleBob:
  background_b: 255
  background_g: 150
  background_r: 69
rosdistro: 'noetic

  '
roslaunch:
  uris:
    host_IDOFComputer: http://YOURCOMPUTERID:PORT/
rosversion: '1.15.14

  '
run_id: 1b8e974c-1280-11ed-8f3e-00155d7317b7
~~~

If we need to save the parameters to a file we can do so with the `dump` command. Let's save the data to `params.yaml`:
~~~
$ rosparam dump params.yaml
~~~

This way if we are making some mistakes and set a parameter to a value that is not correct we can easily get the right
parameter setting back (example below):
~~~
$ rosparam set /TurtleBob/background_r 86
$ rosservice call /clear
$ rosparam load params.yaml
$ rosservice call /clear
~~~

### Logging
Nodes in ROS have different types of logging levels which are logging different kind of notifications. The hierarchical
level from the highest to the lowest is the following:
- Fatal
- Error
- Warn
- Info
- Debug

With `rqt_console` we can connect to the ROS logging framework and easily get the notifications on a chosen level. Let's
try it out:
~~~
[Terminal 4]: $ rosrun rqt_console rqt_console
[Terminal 5]: $ rosrun rqt_logger_level rqt_logger_level
~~~
![](pics/ex02_rqt_logger.png)

Now let's move around our turtle. The interesting part will come to us when the turtle hits a wall.

![](pics/ex02_turtlewallhit.png)

We are now having some Warn messages in the rqt console.

### Bag files
Sometimes it is usable if we save messages posted to (all or a few) topics during an execution. For this purpose ROS has
a file type called [Bagfile](https://wiki.ros.org/rosbag). Now we will see how can we record such and play it back 
after.

We will use the same system that we have so far with the `roscore`, `TurtleBob` and the `teleop_key`.

First, we need to store our bag files somewhere. For this purpose we make a very creatively named dictionary called 
`bagfiles` and move into the dictionary:

~~~
[Terminal 4]: $ mkdir ~/bagfiles
[Terminal 4]: $ cd ~/bagfiles
~~~

We have the following active topics:

~~~
[Terminal 4]: $rostopic list

/rosout
/rosout_agg
/turtle1/cmd_vel
/turtle1/color_sensor
/turtle1/pose
~~~

Now let's record some messages and save it as `firstbagfile.bag`

~~~
[Terminal 4]: $ rosbag record -O firstbag.bag -a
~~~

Move TurtleBob with the `teleop_key` and when we get done with it simply just give to `Terminal 4` a `ctrl + C`, this
way stopping the recording.

After that we can replay our messages and with that the execution.

~~~
[Terminal 4]: $ rosbag play firstbag.bag
~~~
We can start from a defined point with `-s` or with a ratio of the playing speed with `-r`.

We can also get some information about the bagfile
~~~
[Terminal 4]: $ rosbag info firstbag.bag

path:        firstbag.bag
version:     2.0
duration:    30.3s
start:       Aug 06 2022 15:01:55.25 (1659790915.25)
end:         Aug 06 2022 15:02:25.53 (1659790945.53)
size:        266.8 KB
messages:    3773
compression: none [1/1 chunks]
types:       geometry_msgs/Twist [9f195f881246fdfa2798d1d3eebca84a]
             rosgraph_msgs/Log   [acffd30cd6b6de30f120938c17c593fb]
             turtlesim/Color     [353891e354491c51aabe32df673fb446]
             turtlesim/Pose      [863b248d5016ca62ea2e895ae5265cf9]
topics:      /rosout                    3 msgs    : rosgraph_msgs/Log
             /turtle1/cmd_vel          12 msgs    : geometry_msgs/Twist
             /turtle1/color_sensor   1879 msgs    : turtlesim/Color
             /turtle1/pose           1879 msgs    : turtlesim/Pose
~~~

Sometimes it is also useful to record only a subset of the message flow.

### Launch files
Sometimes (as probably you already noticed) is very inconvenient to use multiple nodes in ROS (specially if you have 
more than 3 or 4) to this challenge we will learn to make a [launchfile](http://wiki.ros.org/roslaunch). This tool
enables us to easily launch multiple nodes simultaneously. Let's make a new package for this exercise. (all nodes can be
killed).

~~~
$ cd ~/catkin_ws/src
$ catkin_create_pkg ex02 roscpp rospy std_msgs actionlib actionlib_msgs
$ roscd ex02
~~~

Now let's make a directory for the launch files called `launch` and make our `turtlemimic.launch` file.

~~~
$ mkdir launch
$ cd launch
$ touch turtlemimic.launch
$ nano turtlemimic.launch
~~~

Content of `turtlemimic.launch` file:

~~~
<launch>
  <group ns="turtlesim1">
    <node pkg="turtlesim" name="sim" type="turtlesim_node"/>
  </group>

  <group ns="turtlesim2">
    <node pkg="turtlesim" name="sim" type="turtlesim_node"/>
  </group>

  <node pkg="turtlesim" name="mimic" type="mimic">
    <remap from="input" to="turtlesim1/turtle1"/>
    <remap from="output" to="turtlesim2/turtle1"/>
  </node>
</launch>
~~~

With this launch file our goal is to mimic one turtle's movement with an another. In this launch file between the
`launch` tags we have three portion of codes, two group and a node. 

In the first two portions are groups that are very similar, these will operate our turtles. First group has a namespace
called `turtlesim1` and the second group has namespace called `turtlesim2`. Both are using the `turtlesim` package with
the name of `sim` and with node type of `turtlesim_node`.

The most interesting part is the last one where the magic will happen. We start a node that's function will be to make
the mimic hapen. It is a simple remapping node that remaps messages from the input side of the topic this time to
`/turtlesim1/turtle1` and the output side to the `/turtlesim2/turtle1`. This way `turtlesim2` will mimic `turtlesim1`.

Let's run the launchfile:
~~~
$ roslaunch ex02 turtlemimic.launch
~~~
NOTE: it automatically starts a roscore as well.

The two turtlesim node is now running, and we can try out to somehow move the turtles. For example with the following 
already known command
~~~
[Terminal 2]: $ rostopic pub /turtlesim1/turtle1/cmd_vel geometry_msgs/Twist -r 1 -- '[2.0, 0.0, 0.0]' '[0.0, 0.0, -1.8]'
~~~

![](pics/ex02_turtlemimic.png)

Let's examine what just happened with the `rqr_graph`:

![](pics/ex02_turtlemimic_graph.png)


We learned so far how to build a system and how to examine it. In the [next lecture](docs/ROS-Communication-1) we will 
start to learn the customization of the communication between nodes.