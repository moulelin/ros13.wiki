


### Actions

A ROS [action](http://wiki.ros.org/actionlib) is very similar to a service, it is a one-to-one communication. However 
sometimes You want to be able to cancel Your request or have periodically feedback of the required process. For this
demand ROS has a non-blocking way of one-to-one communication called Action. The logic of the establishment of such
communication will be very similar to the previous lectures Topics and Services. Let's dive in.

First we make our package for this practice:
~~~
$ cd ~/catkin_ws/src
$ catkin_create_pkg ex04 roscpp rospy std_msgs actionlib actionlib_msgs
$ roscd ex04
~~~

Let's examine the `package.xml`, we will the following two lines uncommented:

~~~
...
<build_depend>message_generation</build_depend>
...
<exec_depend>message_runtime</exec_depend>
...
~~~

After that let's see the `CMakeLists.txt` and modify it so the following lines will be the same:

~~~
find_package(catkin REQUIRED COMPONENTS 
  actionlib
  actionlib_msgs
  roscpp
  rospy
  std_msgs
  message_generation
)

... 
 
add_action_files(
  FILES
  my_action.action
)
...

generate_messages(                       
  DEPENDENCIES
  actionlib_msgs
  std_msgs
)
...
~~~

Now we will make our action's definition. It is very similar to the previous definition except that we will have three
part which will be in order the goal, result and feedback. Let's make the file called `my_action.action` in a directory 
called `action` (in `ex04` package):
~~~
$ mkdir action
$ cd action
$ touch my_action.action
$ nano my_action.action
~~~

And we fill the file with the followings:

~~~
uint32 cnt
---
string result_msg
---
uint32 cnt_elapsed
~~~

The current goal will be to count to a given number and then stop, while periodically giving the feedback of the 
counting. Now let's build our package:
~~~
$ cw
$ catkin_make
~~~

Now let's make our nodes:
~~~
$ roscd ex04
$ mkdir scripts
$ touch my_actserver.py
$ touch my_actclient.py
$ chmod +x my_actserver.py
$ chmod +x my_actclient.py
~~~

Let's fill the `my_actserver.py`. We have our usual frame first. We include the Action, Feedback and Result part of the
message that we will send. And we have the node initialization part:

~~~
#! /usr/bin/env python3

import rospy
import actionlib
from ex04.msg import my_actionAction, my_actionFeedback, my_actionResult

...

if __name__ == '__main__':
    rospy.init_node('cnt_action')
    server = MyCounter(rospy.get_name())
    rospy.spin()

~~~

Now we need to make our Object that will do the task. Let's call it `MyCounter` and make the initialization phase:

~~~
class MyCounter(object):
    _fb = my_actionFeedback()               
    _res = my_actionResult()                
    
    def __init__(self,name):
        self._action_name = name

        self._as = actionlib.SimpleActionServer(self._action_name, my_actionAction, execute_cb= self.exec_cb, auto_start = False)

        self._as.start()
        rospy.loginfo('Action server started...')

~~~

First we make an instance of the action's feedback and result. Then in the init method we give a name to the object,
then we make the action server with the action servers name, the type of the action message (`my_actionAction`), 
with the callback function that will be called `exec_cb` and we turn off the automatic start of the node. After this we
start the action server, and we log a message that the server is started.

The callback function will look like the following:

~~~
    def exec_cb(self,goal):
        rate = rospy.Rate(1)
        success = True
        self._fb.cnt_elapsed = 0

        rospy.loginfo('%s is counting to %i with frequency of 1s'%(self._action_name,goal.cnt))

        for cnt_idx in range(0,goal.cnt):
            if self._as.is_preempt_requested():
                rospy.loginfo('%s: Preempted' % self._action_name)
                self._as.set_preempted()
                success = False
                break

            self._fb.cnt_elapsed = cnt_idx
            self._as.publish_feedback(self._fb)
            rate.sleep()

        if success:
            self._res.result_msg = 'Successfully completed action'
            rospy.loginfo('%s: Succeeded' % self._action_name)
            self._as.set_succeeded(self._res)
~~~

First we initialize our variables (rate, success, cnt_elapsed). Then we log the starting message. After this we are 
running a loop that will do the counting. After that if we achieved our goal we send the result message

You should have a script like this:

~~~
#! /usr/bin/env python3

import rospy
import actionlib
from ex04.msg import my_actionAction, my_actionFeedback, my_actionResult

class MyCounter(object):
    _fb = my_actionFeedback()               
    _res = my_actionResult()                
    
    def __init__(self,name):
        self._action_name = name

        self._as = actionlib.SimpleActionServer(self._action_name, my_actionAction, execute_cb= self.exec_cb, auto_start = False)

        self._as.start()
        rospy.loginfo('Action server started...')
        
    def exec_cb(self,goal):
        rate = rospy.Rate(1)
        success = True
        self._fb.cnt_elapsed = 0

        rospy.loginfo('%s is counting to %i with frequency of 1s'%(self._action_name,goal.cnt))

        for cnt_idx in range(0,goal.cnt):
            if self._as.is_preempt_requested():
                rospy.loginfo('%s: Preempted' % self._action_name)
                self._as.set_preempted()
                success = False
                break

            self._fb.cnt_elapsed = cnt_idx
            self._as.publish_feedback(self._fb)
            rate.sleep()

        if success:
            self._res.result_msg = 'Successfully completed action'
            rospy.loginfo('%s: Succeeded' % self._action_name)
            self._as.set_succeeded(self._res)        

if __name__ == '__main__':
    rospy.init_node('cnt_action')
    server = MyCounter(rospy.get_name())
    rospy.spin()
    
~~~

The client side script's frame is very similar:

~~~
#! /usr/bin/env python3

import rospy
import actionlib
from ex04.msg import my_actionAction, my_actionGoal, my_actionResult

...

if __name__ == '__main__':
    try:
        rospy.init_node('mycounter_ac')
        result = cnt_client()
        rospy.loginfo(result.result_msg)
    except rospy.ROSInterruptException:
        print('program interrupted before completion')

~~~

And the `cnt_client` function is the following:

~~~
def cnt_client():
    client = actionlib.SimpleActionClient('cnt_action',my_actionAction)
    rospy.loginfo('Waiting for action server...')
    client.wait_for_server()

    goal = my_actionGoal(cnt = 10)
    print(goal)
    client.send_goal(goal)
    rospy.loginfo ('Goal sent...')
    # if we want a blocking type of communication then we need to use:
    # client.wait_for_result()

    for cnt_idx in range (0,10):
        print('Doing something else during while the server doing the processing...')
        rospy.sleep(2)

    return client.get_result()
~~~

We start the client with the `cnt_action` action and the `my_actionAction` type, and we wait fot the server. After that
we set the goal to 10 and send it. And finally we do something else, and when done we return the result.

You should have a script like this:

~~~
#! /usr/bin/env python3

import rospy
import actionlib
from ex04.msg import my_actionAction, my_actionGoal, my_actionResult

def cnt_client():
    client = actionlib.SimpleActionClient('cnt_action',my_actionAction)
    rospy.loginfo('Waiting for action server...')
    client.wait_for_server()

    goal = my_actionGoal(cnt = 10)
    print(goal)
    client.send_goal(goal)
    rospy.loginfo ('Goal sent...')
    # if we want a blocking type of communication then we need to use:
    # client.wait_for_result()

    for cnt_idx in range (0,10):
        print('Doing something else during while the server doing the processing...')
        rospy.sleep(2)

    return client.get_result()

if __name__ == '__main__':
    try:
        rospy.init_node('mycounter_ac')
        result = cnt_client()
        rospy.loginfo(result.result_msg)
    except rospy.ROSInterruptException:
        print('program interrupted before completion')

~~~

Let's try out the nodes:
~~~
[Terminal 1]: $ roscore

[Terminal 2]: $ rosrun ex04 my_actserver.py
[INFO] [1660213787.018230]: Action server started...

[Terminal 3]: $ rosrun ex04 my_actclient.py
[INFO] [1660213882.094909]: Waiting for action server...
cnt: 10
[INFO] [1660213882.172189]: Goal sent...
Doing something else during while the server doing the processing...
Doing something else during while the server doing the processing...
Doing something else during while the server doing the processing...
Doing something else during while the server doing the processing...
Doing something else during while the server doing the processing...
Doing something else during while the server doing the processing...
Doing something else during while the server doing the processing...
Doing something else during while the server doing the processing...
Doing something else during while the server doing the processing...
Doing something else during while the server doing the processing...
[INFO] [1660213902.201869]: Successfully completed action

[while in Terminal 2]:
[INFO] [1660213882.174181]: /cnt_action is counting to 10 with frequency of 1s
[INFO] [1660213892.175776]: /cnt_action: Succeeded
~~~

So far we can call the action, but we can't see the feedback. Now let's make a new client that has some more 
functionality:

~~~
$ roscd ex04
$ cd scripts
$ touch my_actclient2.py
$ chmod +x my_actclient2.py
$ nano my_actclient2.py
~~~

We add three callback function for the active state, the done stat and for the feedback.

~~~
def callback_active():
    rospy.loginfo("Action server is processing the goal")

def callback_done(state, result):
    rospy.loginfo("Action server is done. State: %s, result: %s" % (str(state), str(result)))

def callback_feedback(feedback):
    rospy.loginfo("Feedback:%s" % str(feedback))
~~~

this we integrate to the goal sending command:

~~~
...
client.send_goal(goal, active_cb=callback_active, feedback_cb=callback_feedback,done_cb=callback_done)
...
~~~


And we add a mechanism that will shut down the communication if we don't get the result in time:

~~~
    ...
    for cnt_idx in range (0,2):
        print('Doing something else during while the server doing the processing...')
        rospy.sleep(0.5)
    done_intime=client.wait_for_result(rospy.Duration.from_sec(1.0))
    if done_intime:
        result=client.get_result()
        return result.result_msg

    else:
        print('Time is up')
        return -1
    ...

...
if __name__ == '__main__':
    try:
        rospy.init_node('mycounter_ac')
        rospy.loginfo(cnt_client())
    except rospy.ROSInterruptException:
        print('program interrupted before completion')

...
~~~

You should have something like this:

~~~
#! /usr/bin/env python3

import rospy
import actionlib
from ex04.msg import my_actionAction, my_actionGoal, my_actionResult

def cnt_client():
    client = actionlib.SimpleActionClient('cnt_action',my_actionAction)
    rospy.loginfo('Waiting for action server...')
    client.wait_for_server()

    goal = my_actionGoal(cnt = 10)
    print(goal)
    client.send_goal(goal, active_cb=callback_active, feedback_cb=callback_feedback,done_cb=callback_done)
    rospy.loginfo ('Goal sent...')
    # if we want a blocking type of communication then we need to use:
    # client.wait_for_result()

    for cnt_idx in range (0,2):
        print('Doing something else during while the server doing the processing...')
        rospy.sleep(0.5)
    done_intime=client.wait_for_result(rospy.Duration.from_sec(1.0))
    if done_intime:
        result=client.get_result()
        return result.result_msg

    else:
        print('Time is up')
        return -1

def callback_active():
    rospy.loginfo("Action server is processing the goal")

def callback_done(state, result):
    rospy.loginfo("Action server is done. State: %s, result: %s" % (str(state), str(result)))

def callback_feedback(feedback):
    rospy.loginfo("Feedback:%s" % str(feedback))


if __name__ == '__main__':
    try:
        rospy.init_node('mycounter_ac')
        rospy.loginfo(cnt_client())
    except rospy.ROSInterruptException:
        print('program interrupted before completion')

~~~

if we start the new node we will get this:
~~~
$ rosrun ex04 my_actclient2.py
[INFO] [1660215014.624865]: Waiting for action server...
cnt: 10
[INFO] [1660215014.688375]: Goal sent...
Doing something else during while the server doing the processing...
[INFO] [1660215014.690397]: Action server is processing the goal
[INFO] [1660215014.691537]: Feedback:cnt_elapsed: 0
Doing something else during while the server doing the processing...
[INFO] [1660215015.690659]: Feedback:cnt_elapsed: 1
[INFO] [1660215016.691587]: Feedback:cnt_elapsed: 2
Time is up
[INFO] [1660215016.693255]: -1
~~~


### (Advanced Topic) Nodelets

So far we learned how to use communication patterns that are using the TCP communication (topics, services, actions). 
The common in these patterns that they can be used in separated machines, and they are always copying the data they get.
Sometimes we have nodes running on one machine (as we had so far) and we need faster communication. For this purpose
we can use [nodelets](http://wiki.ros.org/nodelet). Nodelets are piece of programs which are using pointers to avoid 
the demanding copying. One drawback is that, unlike the other three pattern where multiple kind of programming language
is usable, nodelets are only available in C++.

We make a new package for this exercise. Let's name it as `ex04_nodelets`:

~~~
$ cs
$ catkin_create_pkg ex04_nodelets roscpp nodelet std_msgs
$ roscd ex04_nodelets
$ cd src
$ touch nodelet_exercise_code.cpp
~~~


We will need a plugin description file which will be an xml file, in the directory where the `package.xml` and 
`CMakeLists.txt` are:
~~~
$ roscd ex04_nodelets
$ touch nodelet_ex.xml
~~~

The content should be:

~~~
<library path="lib/libex04_nodelets">
    <class name="nodelet_exercise/Hello" type="nodelet_exercise::Hello" base_class_type="nodelet::Nodelet">
        <description>
            A node to republish a message
        </description>
    </class>
</library>
~~~

Basically what this code says is that inside the `devel` directory we can reach the library in the 
`lib/libex04_nodelets`. We also need to specify the name and the type and from which class is it derived. And some 
description.

We want to use this code sd we need to integrate it to the `package.xml`, we modify the export so we add the following
line inside it:

~~~
...
<export>
 <nodelet plugin="${prefix}/nodelet_ex.xml"/>
</export>
...
~~~

And check the `CMakeLists.txt` (around line 124 and 149):

~~~
...  
## Declare a C++ library
 add_library(ex04_nodelets
   src/nodelet_exercise_code.cpp
 )
...
 target_link_libraries(ex04_nodelets
   ${catkin_LIBRARIES}
 )
…
~~~

In the `src` directory of our package we create the .cpp file for the node:

~~~
$ cd ~/catkin_ws/src/ex04_nodelets/src
$ nano nodelet_exercise_code.cpp
~~~

We will start with the includes:

~~~
#include <pluginlib/class_list_macros.h>
#include <nodelet/nodelet.h>

#include <ros/ros.h>
#include <std_msgs/String.h>
#include <stdio.h>
~~~
We include `class_list_macros` and `nodelet.h` to access the `pluginlib` APIs and nodelet APIs. We also
include the `ros.h` and `std_msgs/String` because we will send a string message and then process it.

After that we will use a namespace called `nodelet_exercise`. We create the nodelet class `Hello` that inherits a 
standard nodelet base class. All nodelet classes should inherit from the nodelet base class and be dynamically loadable
using pluginlib. We instantiate the publisher called `pub` and the subscriber called `sub`. Finally, we export `Hello`
as a plugin for the dynamic loading.

~~~
namespace nodelet_exercise
{

class Hello : public nodelet::Nodelet
{


...

  ros::Publisher pub;
  ros::Subscriber sub;

};

}

PLUGINLIB_EXPORT_CLASS(nodelet_exercise::Hello, nodelet::Nodelet);
~~~

Inside the class we create the `onInit()` function. This function should not block or do significant work. Inside the 
function, we are creating a `NodeHandle` object, topic publisher, and subscriber on the `msg_out` and `msg_in` topics,
respectively. There are macros to print debug messages while executing a nodelet. Here, we use `NODELET_DEBUG` to print 
debug messages in the console. The subscriber is tied up with a `callback()` callback function, which is inside the 
`Hello` class.:

~~~
private:
	virtual void onInit()
	{
		ros::NodeHandle& private_nh = getPrivateNodeHandle();
		NODELET_DEBUG("Initialized the Nodelet");
		pub = private_nh.advertise<std_msgs::String>("msg_out",5);
		sub = private_nh.subscribe("msg_in",5, &Hello::callback, this);
	}

~~~

Callback function:

~~~
	void callback(const std_msgs::StringConstPtr input)
	{
		std_msgs::String output;
		output.data = input->data;

		NODELET_DEBUG("Message data = %s",output.data.c_str());
		ROS_INFO("Message data = %s",output.data.c_str());
		pub.publish(output);		
	}
~~~

We "process" (print) the data from the `/msg_in` topic and publish them to the `msg_out` topic.

The full content of the file should look like this:

~~~
#include <pluginlib/class_list_macros.h>
#include <nodelet/nodelet.h>

#include <ros/ros.h>
#include <std_msgs/String.h>
#include <stdio.h>


namespace nodelet_exercise
{

class Hello : public nodelet::Nodelet
{

private:
	virtual void onInit()
	{
		ros::NodeHandle& private_nh = getPrivateNodeHandle();
		NODELET_DEBUG("Initialized the Nodelet");
		pub = private_nh.advertise<std_msgs::String>("msg_out",5);
		sub = private_nh.subscribe("msg_in",5, &Hello::callback, this);
	}
	
	void callback(const std_msgs::StringConstPtr input)
	{
		std_msgs::String output;
		output.data = input->data;

		NODELET_DEBUG("Message data = %s",output.data.c_str());
		ROS_INFO("Message data = %s",output.data.c_str());
		pub.publish(output);		
	}

  ros::Publisher pub;
  ros::Subscriber sub;

};

}

PLUGINLIB_EXPORT_CLASS(nodelet_exercise::Hello, nodelet::Nodelet);

~~~

Now we can build our package:
~~~
$ cw 
$ catkin_make
~~~

And after the building we can try out what we made:

First we need to run a nodelet manager. This executable program is listening to the ROS services and dynamically loads
nodelets.

~~~
[Terminal 1]: $ roscore
[Terminal 2]: rosrun nodelet nodelet manager __name:=nodelet_manager
[ INFO] [1660298290.642989100]: Initializing nodelet with 8 worker threads.
~~~

Then let's start our nodelet:
~~~
[Terminal 3] $ rosrun nodelet nodelet load nodelet_exercise/Hello nodelet_manager __name:=nodelet1
[ INFO] [1660298383.609920100]: Loading nodelet /nodelet1 of type nodelet_exercise/Hello to manager nodelet_manager 
with the following remappings:
~~~

We can check what topics were made:
~~~
$ rostopic list
/nodelet1/msg_in
/nodelet1/msg_out
/nodelet_manager/bond
/rosout
/rosout_agg
~~~

And let's publish something:

~~~
[Terminal 4]: $ rostopic pub /nodelet1/msg_in std_msgs/String "Hello" -r 1

[in Terminal 2]:
[ INFO] [1660298537.441629800]: Message data = Hello
[ INFO] [1660298538.441194900]: Message data = Hello
[ INFO] [1660298539.441164200]: Message data = Hello
[ INFO] [1660298540.441645100]: Message data = Hello
[ INFO] [1660298541.441206200]: Message data = Hello
[ INFO] [1660298542.441770700]: Message data = Hello
~~~

We can also make a launch file:

~~~
$ roscd ex04_nodelets
$ mkdir launch
$ cd launch
$ touch nodelet_example.launch
$ nano nodelet_example.launch
~~~

Which content should be:

~~~
<launch>
<!-- Started nodelet manager -->
 <node pkg="nodelet" type="nodelet" name="standalone_nodelet" args="manager" output="screen"/>
<!-- Starting first nodelet -->
 <node pkg="nodelet" type="nodelet" name="test1" args="load nodelet_exercise/Hello standalone_nodelet" output="screen">
 </node>
<!-- Starting second nodelet --> 
<node pkg="nodelet" type="nodelet" name="test2" args="load nodelet_exercise/Hello standalone_nodelet" output="screen">
 </node>
</launch> 
~~~

If we run this we get two nodelets.
~~~
$ roslaunch ex04_nodelets nodelet_example.launch
~~~

Let's see the topics that were made this time:
~~~
$ rostopic list
/rosout_agg
/standalone_nodelet/bond
/test1/msg_in
/test1/msg_out
/test2/msg_in
/test2/msg_out
~~~

And also check on the system with `rqt_graph`:
~~~
rqt_graph
~~~
![](pics/ex04_rqt.png)

In this practice we learned about Actions and Nodelets. For the better understanding og nodelets it can be useful to
understand the usage plugins in ROS which is also an advanced topic (and unfortunately out of our scope). In the [next 
practice](docs/Robot-modeling-1) we will start to 3D model robots.

### Optional Home Work

1. Make a Client-Server node pair that:
   1. The Client sends the current timestamp and the Server decides whether it is divisible by 10.
   2. The client sends a measurement that is in metres (a random number) and the Server returns it in feets.
2. Make a node that can control the movement of the turtle. When it is called it should have 2 arguments (x and y
coordinates) that will be the goal coordinates of the turtle.






