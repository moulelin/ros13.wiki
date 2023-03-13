
### Our WorkSpace

As always first we will need a workspace to work in. For this purpose we make one for this course. As we are using
[catkin](http://wiki.ros.org/catkin) (Low-level build system macros and infrastructure for ROS) let our workspace's
name be `catkin_ws` (also this name is used as conventional workspace name). More details about catkin 
[here](http://wiki.ros.org/catkin/conceptual_overview).

~~~
$ mkdir -p ~/catkin_ws/src
$ cd ~/catkin_ws
$ catkin_make
~~~
With this three lines of code first we make a directory in our home directory ("~/") called catkin_ws and a sub 
folder called src in it. Then we move to the catkin_ws folder, and finally we build it. (currently we don't have
projects to build but that is not a problem)

NOTE: if You have an error on Ubuntu or WSL like <b>"CMake error at CMakeLists.txt:30 (project): No CMAKE_C_COMPILER
could be found"</b> most of the time it can be handled by this command:
~~~
$ sudo apt-get update && sudo apt-get install build-essential
~~~
If no error occurred during our first build, then we should see the following structure in the workspace
~~~
.
├── build
├── devel
└── src
~~~
Here `build` contains all built files; `devel` contains files for the development and `src` contains
the source codes.

We should also check whether <b>"source ~/catkin_ws/devel/setup.bash"</b> is in the file (probably at the end).
~~~
$ nano ~/.bashrc
~~~
If not then add it.
~~~
$ echo 'source ~/catkin_ws/devel/setup.bash' >> ~/.bashrc
~~~

We also can add some lines defining some aliases for the faser work like:
~~~
alias eb='nano ~/.bashrc'
alias sb='source ~/.bashrc'
alias gs='git status'
alias gp='git pull'
alias cw='cd ~/catkin_ws'
alias cs='cd ~/catkin_ws/src'
alias cm='cd ~/catkin_ws && catkin_make'
~~~
NOTE: A restart of the terminal or use the 
~~~
$ source ~/.bashrc
~~~
command that will apply the changes.

If the `.bashrc` file is opened, the following lines should be seen at the bottom:
~~~
source /opt/ros/noetic/setup.bash
source ~/catkin_ws/devel/setup.bash

alias eb='nano ~/.bashrc'
alias sb='source ~/.bashrc'
alias gs='git status'
alias gp='git pull'
alias cw='cd ~/catkin_ws'
alias cs='cd ~/catkin_ws/src'
alias cm='cd ~/catkin_ws && catkin_make'
~~~
We can see that there is two lines of sourcing, the given path are determining where will be looked for packages.
The first source `/opt/ros/noetic/setup.bash` this gives a list of the installed packages. `/opt` is a hidden and 
secured folder, but that is okay for us, the packages installed here we don't need to modify. The second sourcing is
the `~/catkin_ws/devel/setup.bash` which is the `devel` folders `setup.bash` where are the necessary informations about
our files for the ROS.

### Building our first example project: 01_basics
Usually a package is stored in the `catkin_ws/src/[PACKAGE_NAME]`. For making our first package let's move into the 
`src` folder and use the <b>catkin_create_pkg</b> command like that is shown below.

~~~
$ cd ~/catkin_ws/src 
$ catkin_create_pkg ex01_basics roscpp rospy std_msgs actionlib actionlib_msgs
~~~
We need to specify our package's name first (`ex01_basics`) and then all the dependencies that are needed for the 
operation (`roscpp rospy std_msgs actionlib actionlib_msgs`).

NOTE: When naming our package always be careful about the conventions (lower case letters, underscores and hyphens)

The command above will make an empty `src` and `inc` folder and a `CMakeList.txt` and `package.xml` files. Our defined
dependencies are included in these files (but we can add some more dependencies if it is needed).

Let's see now the currently important parts of the two files:

<b>CMakeList.txt</b>

~~~
cmake_minimum_required(VERSION 3.0.2)
project(ex01_basics)

## Compile as C++11, supported in ROS Kinetic and newer
# add_compile_options(-std=c++11)

## Find catkin macros and libraries
## if COMPONENTS list like find_package(catkin REQUIRED COMPONENTS xyz)
## is used, also find other catkin packages
find_package(catkin REQUIRED COMPONENTS
  actionlib
  actionlib_msgs
  roscpp
  rospy
  std_msgs
)
~~~
We can see at the bottom of this part of the content that as it was expected the dependencies were added to the
`find_package` part. It is a good practice to always specify at least one dependency at the creation of the package. 

<b>package.xml</b>

~~~
<?xml version="1.0"?>
<package format="2">
  <name>ex01_basics</name>
  <version>0.0.0</version>
  <description>The ex01_basics package</description>

  <!-- One maintainer tag required, multiple allowed, one person per tag -->
  <!-- Example:  -->
  <!-- <maintainer email="jane.doe@example.com">Jane Doe</maintainer> -->
  <maintainer email="mark@todo.todo">mark</maintainer>


  <!-- One license tag required, multiple allowed, one license per tag -->
  <!-- Commonly used license strings: -->
  <!--   BSD, MIT, Boost Software License, GPLv2, GPLv3, LGPLv2.1, LGPLv3 -->
  <license>TODO</license>
  ...
  <buildtool_depend>catkin</buildtool_depend>
  <build_depend>actionlib</build_depend>
  <build_depend>actionlib_msgs</build_depend>
  <build_depend>roscpp</build_depend>
  <build_depend>rospy</build_depend>
  <build_depend>std_msgs</build_depend>
  <build_export_depend>actionlib</build_export_depend>
  <build_export_depend>actionlib_msgs</build_export_depend>
  <build_export_depend>roscpp</build_export_depend>
  <build_export_depend>rospy</build_export_depend>
  <build_export_depend>std_msgs</build_export_depend>
  <exec_depend>actionlib</exec_depend>
  <exec_depend>actionlib_msgs</exec_depend>
  <exec_depend>roscpp</exec_depend>
  <exec_depend>rospy</exec_depend>
  <exec_depend>std_msgs</exec_depend>
  ...
</package>
~~~
This file defines properties about the package such as the package name, version numbers, authors, maintainers,
and dependencies on other catkin packages ([more details](https://wiki.ros.org/catkin/package.xml)). Here we excluded
some parts for the better reading, the important part here is the dependencies. We can see that in our file three
types is distinguished.
- `build_depend` stands for the Build Dependencies which specify which packages are needed to build this package.
This is the case when any file from these packages is required at build time.
- `build_export_depend` stands for the Build Export Dependencies which specify which packages are needed to build 
libraries against this package. This is the case when you transitively include their headers in public headers in this
package.
- `exec_depend` stands for the Execution Dependencies which specify which packages are needed to run code in this 
package. This is the case when you depend on shared libraries in this package

There is three more type of dependency. A more detailed description of them can be found 
[here](https://wiki.ros.org/catkin/package.xml#Dependencies)

As summary these steps are needed to start a package:
1. moving to the right folder (in our case: `~/catkin_ws/src)
2. make a package with the command `catkin_create_pkg`
3. check the content of `CMakeList.txt` and `package.xml`

Now that we have our package let's make a simple node. We don't need to understand the exact
mechanism behind them, that will be part of an another lesson, now we need them only to demonstrate the process of a
package making and the examination of them.

### First node

First we need to make a folder for scripts, and inside make two python files for the nodes.
~~~
$ mkdir -p ~/catkin_ws/src/ex01_basics/scripts
$ cd ~/catkin_ws/src/ex01_basics/scripts
$ touch basic_node.py
~~~

After that we need to add the following script below to our python file.

<b>basic_node.py</b>
~~~
#!/usr/bin/env python3
import rospy

count = 0
rospy.init_node('basic_node')   # Init the node with name "basic_node"
rate = rospy.Rate(1)  # 1Hz

while not rospy.is_shutdown():  # run the node until Ctrl-C is pressed
    # print info to std out
    rospy.loginfo("simple_node in python is running. count= %d", count)
    count += 1
    rate.sleep()               # The loop runs at 1Hz

~~~
NOTE: If You are editing on Windows (WSL case) then You will need to convert the file. For this purpose the following
commands will be needed to make the script work, otherwise it will drop an error like:
<b>/usr/bin/env: ‘python3\r’: No such file or directory</b>
~~~
$ sudo apt install dos2unix
$ dos2unix ~/catkin_ws/src/ex01_basics/scripts/basic_node.py
~~~
Now let's make our file executable:
~~~
$ chmod +x basic_node.py
~~~

And run in the node. Remember we need also a roscore so we will need 2 terminals:
~~~
[Terminal 1]: $ roscore
[Terminal 2]: $ rosrun ex01_basics basic_node.py
~~~
You should see something like this:
![](pics/ex01_basic_node.png)

As a summary we can say that to make a runnable script the following steps needs to be done:
1. (if it is not already done then) making a `scripts` folder in our project
2. making our file (for example with the `touch` command)
3. writing the script
4. (optionally if needed) convert our file to unix compatible file
5. making the file executable (with `chmod +x`)
6. run a `roscore`
7. run the node with `rosrun`
8. (when/if we want to stop or kill a node then) ctrl + C

This `basic_node` is not really useful nor much interesting but as a "Hello ROS" will do it. Now let's move on to a 
bit more exciting example, let's do a Publisher - Subscriber node pair. The deep understanding in details of these
nodes will be aimed also in the next lecture.

### Publisher - Subscriber node pair

To make the two nodes we need to create the two files, make them executable and copy the content below.
~~~
$ touch publisher.py
$ touch subscriber.py
$ chmod +x publisher.py
$ chmod +x subscriber.py
~~~

publisher.py
~~~
#!/usr/bin/env python3
import rospy
from std_msgs.msg import Int32 # Message type used in the node

rospy.init_node('publisher')   # Init the node with name 'publisher'
pub = rospy.Publisher('publisher_topic', Int32, queue_size=10)
rospy.loginfo('Publisher Python node has started and publishing data on publisher_topic')

rate = rospy.Rate(1)           # 1Hz
count = Int32()                # Count is now a ROS Int32 type variable that is ready to be published
count.data = 0                 # Initializing count

while not rospy.is_shutdown(): # Run the node until Ctrl+C is pressed
    pub.publish(count)         # Publishing data on topic 'publisher_topic'
    count.data += 1
    rate.sleep()               # The loop runs at 1Hz
~~~

subscriber.py
~~~
#!/usr/bin/env python3
import rospy
from std_msgs.msg import Int32    # Message type used in the node

def sub_callback(msg):
    rospy.loginfo('Received data from publisher_topic: %d', msg.data)

rospy.init_node('subscriber_py') # Init the node with name 'subscriber_py'
rospy.Subscriber('publisher_topic', Int32, sub_callback, queue_size = 10)
rospy.loginfo('Subscriber_py node has started and subscribed to publisher_topic')
rospy.spin()
~~~

Now we need to run both node and the roscore in separate terminals:
~~~
[Terminal 1]: $ roscore
[Terminal 2]: $ rosrun ex01_basics publisher.py
[Terminal 3]: $ rosrun ex01_basics subscriber.py
~~~

![](pics/ex01_PubSub.png)

We can see that the publisher started to publish, and the subscriber is plotting constantly the published data to the 
topic.

### Examination of a nodes
Now let's try out some commands for the examination of the nodes currently running. For this we open a fourth terminal.

First let' find out the ping of sent data by `publisher`:
~~~
$ rosnode ping publisher
~~~
![](pics/ex01_ping.png)

If we look at the image below we can see that however we would expect a 1Hz sending of the messages the case is a bit
different. This can be sometimes crucial in time critic systems. After killing the command we can get the average as 
well.

Now let's stop the ping calculation with `ctrl+C` and list out the active nodes:
~~~
$ rosnode list

/publisher
/rosout
/subscriber_py
~~~

We can see that three nodes are active. Two is our running nodes but there is a third called `rosout` 
[this](http://wiki.ros.org/rosout) is the name of the console log reporting mechanism in ROS

Finally, if we need to get some information about a node just use `info`. Let's try it out on our publisher node:
~~~
$ rosnode info publisher

--------------------------------------------------------------------------------
Node [/publisher]
Publications:
 * /publisher_topic [std_msgs/Int32]
 * /rosout [rosgraph_msgs/Log]

Subscriptions: None

Services:
 * /publisher/get_loggers
 * /publisher/set_logger_level


contacting node http://YOURPCID:PORT/ ...
Pid: 531
Connections:
 * topic: /rosout
    * to: /rosout
    * direction: outbound (CODE - YOURPCID:PORT) [8]
    * transport: TCPROS
~~~

We can see here that the node is publishing to two topic (`publisher_topic` and `rosout`) has no subscriptions and
has two services.

### Examination of a topic
Now, the above examined communication couldn't exist if it was not held on a topic let's see the active topics:
~~~
$ rostopic list

/publisher_topic
/rosout
/rosout_agg
~~~

We see that there is three active topics. `/rosout` and the `/rosout_agg` are always on and helping the plotting and
logging. The first listed topic, called `/publisher_topic`, is ours. Let's examine the topic.

In the fourth terminal (we have already the three terminals for: roscore, publisher, subscriber). Now let's get some 
info about our topic
~~~
$ rostopic info publisher_topic

Type: std_msgs/Int32

Publishers:
 * /publisher (http://YOURPCID:PORT/)

Subscribers:
 * /subscriber_py (http://YOURPCID:PORT/)
~~~

We can see that the topic has a type of: `std_msgs/Int32`, one publisher and one subscriber 

Let's see the bandwidth used by the topic:
~~~
$ rostopic bw publisher_topic
~~~
![](pics/ex01_topicbw.png)

We can see that this command subscribes to the topic and then is constantly plotting the average, mean, minimum and 
maximum of the bandwidth.

We can print out the message on a topic.
~~~
$ rostopic echo publisher_topic
~~~
![](pics/ex01_topicecho.png)

NOTE: if we give an extra `-c` at the end of the command then it will always clear the terminal before printing out the
next message
![](pics/ex01_topicecho2.png)

We also can send data to a topic:
(to see the results let's leave the above used printer command and do the data insertion in a fifth terminal)
~~~
$ rostopic pub publisher_topic std_msgs/Int32 0
~~~
![](pics/ex01_topicpub.png)

NOTE: here we always need to take care of the type of the topic (here it is the numeric valued `std_msg/Int32`)

### rqt
We can have also a visual representation of our system. In this helps us the RQT.
~~~
$ rqt_graph
~~~
![](pics/ex01_rqt.png)

Here we can see that there is one topic (in the rectangle) which has one publisher (our so called /publisher) node and
a subscriber (our /subscriber_py) node in ellipses. In the upper part of the window we also can filer the visualisation.
For more information about rqt visit the [rqt documentation](http://wiki.ros.org/rqt) and the 
[rqt_graph documentation](http://wiki.ros.org/rqt_graph).

The three paragraphs above covers the most used (but obviously not all) commands for a debugging session.

In the [next lesson](docs/Basic-Node-usage) we will learn more about basic usage of nodes. We will start using 
`turtlesim`.