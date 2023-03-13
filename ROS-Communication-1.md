

So far we know how to use different types of ROS communication like the [topic](http://wiki.ros.org/Topics)
based peer-to-peer scheme and  the one-to-one, [service](http://wiki.ros.org/Services) based, communication. The prior
method uses messages and the latter uses services. In this lesson we will make a package with nodes that are using these
methods.

### Topics and messages

Nodes using the peer-to-peer method of communication are sending [messages](http://wiki.ros.org/Messages). For an
understandable communication we need some kind of [definition](http://wiki.ros.org/msg) that tells us what kind onf 
data in which type is sent. For this purpose has ROS the `.msg` files.

The Message description specification is a simplified language where the data filed descriptions and constants are 
listed simply in separated lines in the following syntax:
~~~
fieldtype1 fieldname1
fieldtype2 fieldname2
constanttype1 CONSTANTNAME1=constantvalue1
constanttype2 CONSTANTNAME2=constantvalue2
~~~
For example we can use the following message definition for the location of the mobile robot that has a distance
between it's weels 0.35m:
~~~
float32 x
float32 y
float32 PI=3.1415
float32 WHEEL_DIST=0.35
~~~

| Built in Types          | Python3         |
|-------------------------|-----------------|
| bool                    | bool            |
| int8                    | int             | 
| int16                   | int             |
| int32                   | int             |
| int64                   | int             |
| uint8                   | int(3)          |
| uint16                  | int             |
| uint32                  | int             |
| uint64                  | int             |
| float32                 | float           |
| float64                 | float           |
| string                  | bytes           |
| time                    | rospy.Time      |
| duration                | rospy.Duration  |
| variable-length array[] | tuple(1)        |
| fixed-length array[C]   | tuple(1)        |

We also can use headers for setting frame IDs etc. with ROS `Header`. A Header file always starts with a `Header header`
line. An example:

~~~
Header header

#Standard metadata for higher-level flow data types
#sequence ID: consecutively increasing ID
uint32 seq

#Two-integer timestamp that is expressed as:
# * stamp.secs: seconds (stamp_secs) since epoch
# * stamp.nsecs: nanoseconds since stamp_secs
# time-handling sugar is provided by the client library
time stamp

#Frame this data is associated with
string frame_id
~~~

Now let's make the current exercise's package and make a directory for the messages:
~~~
$ cd ~/catkin_ws/src 
$ catkin_create_pkg ex03 roscpp rospy std_msgs actionlib actionlib_msgs
$ cw
$ catkin_make
$ roscd ex03
$ mkdir msg
~~~

and configure our first custom message, for this we will make a messsage file called `my_message.msg`:

~~~
$ cd msg
$ touch my_message.msg
~~~

the content of `my_message.msg` should be:
~~~
string data
int32 counter
~~~

And we have done it. We have now the message file. Now we need only 2 things. Check the `package.xml` and 
`CMaklists.txt` file to contain all the dependencies. And we will need nodes that can use the messages.

First let's check whether the `package.xml` has all the five dependencies that we gave the creating command. We will
also need the following two lines (they should be commented out, just delete the commenting tags). The prior is needed
for the generation of the messages and the latter is important for the runtime usage of messages.

~~~
...
<build_depend>message_generation</build_depend>
...
<exec_depend>message_runtime</exec_depend>
...
~~~

Let's open the `package.xml`:
~~~
$ nano package.xml
~~~

After we modified the content let's move to the `CMakeList.txt`:
~~~
$ nano CMakeLists.txt
~~~

We need to uncomment / add lines so the following lines will look like:
~~~
cmake_minimum_required(VERSION 3.0.2)
project(ex03)

...

find_package(catkin REQUIRED COMPONENTS
  actionlib
  actionlib_msgs
  roscpp
  rospy
  std_msgs
  message_generation                       # message_generaion package hozzáadása a find_package függvényhez
)

... 

## Generate messages in the 'msg' folder
add_message_files(
   FILES
   my_message.msg                                 # adjuk hozzá az új, egyéni messag-ünk
)

...

## Generate added messages and services with any dependencies listed here
generate_messages(                         # adjuk hozzá a message generálást
  DEPENDENCIES
  actionlib_msgs
  std_msgs
)

...

catkin_package(                            # ez a macro generálja a függőségeket a packagehez
#  INCLUDE_DIRS include
#  LIBRARIES kogrob_03
 CATKIN_DEPENDS actionlib actionlib_msgs roscpp rospy std_msgs message_runtime 
#  DEPENDS system_lib
)
...
~~~

After that we re-build our packages and for a quick check, let's see whether the system sees our message:
~~~
$ cw
$ catkin_make
$ rosmsg show ex03/my_message
~~~

Now let's make the nodes that will use this message. First we make a directory for them and then the nodes:

~~~
$ roscd ex03
$ mkdir scripts
$ cd scripts
$ touch ex03_publisher.py
$ touch ex03_subscriber.py
$ chmod +x ex03_publisher.py
$ chmod +x ex03_subscriber.py
~~~

We start to build up our publisher node in the `ex03_publisher.py`:

We add the following declaration to the first line which makes sure that the script will be executed as a Python3
script:
~~~
#!/usr/bin/env python3
~~~

Then the necessary imports, we need obviously the rospy package for the execution and from our previously made package
the `my_message` which can be found in the `msg` directory:
~~~
import rospy
from ex03.msg import my_message
~~~

Then we add the following lines. The if part is probably familiar if You have used python if not then see the following
[description](https://www.freecodecamp.org/news/if-name-main-python-example/) of this usage. Then we initialize our
node as `my_publisher` with `rospy.init_node` and finally we call the `publisher` function which is the core function 
of the node :

~~~
if __name__ == "__main__":
    rospy.init_node("my_publisher")
    publisher()
~~~

Now let's examine what goes into the `publisher()` function. We make an instance of the `rospy.Publisher` and 
`rospy.Rate` and the message:

~~~
def publisher():

    pub     = rospy.Publisher('ex03_topic', my_message, queue_size=10)
    rate    = rospy.Rate(1)
    msg2send  = my_message()
    
    counter = 0
~~~

In the code snippet above we gave the `pub` instance the parameter `ex03_topic` this will be the topic's name where
the node will publish, we needed to add the type of the message which is currently the `my_message` and we added a 
`queue_size=10` which will limit the amount of queued messages if any of the subscribers in not receiving them fast 
enough. We set the rate to have a 1Hz of frequency. And finally we initialize a variable called `counter` to 0.

Let's see the next part:
~~~
    while not rospy.is_shutdown():
        string2send = "Publishing %d"%counter
        counter += 1

        msg2send.data = string2send
        msg2send.counter = counter
        pub.publish(msg2send)

        rospy.loginfo(string2send)
        rate.sleep()
~~~

As our node will constantly work we make a loop which has a closing condition of shutting down ROS (this means that
`rospy.is_shutdown()` will return a `True` value). We constrict the message we want to send in the `string2send` 
variable then we increment the counter. After that we construct the whole messages (we fill the `data` and `counter`
fields of the messages) and we publish it with the publisher's publish method. Finally we save the string for logging
purposes (and also print to the screen) and wait with `sleep` until the next message sending.

And that's it. You should have a code like this:
~~~
#!/usr/bin/env python3

import rospy
from ex03.msg import my_message

def publisher():

    pub     = rospy.Publisher('ex03_topic', my_message, queue_size=10)
    rate    = rospy.Rate(1)
    msg2send  = my_message()
    
    counter = 0

    while not rospy.is_shutdown():
        string2send = "Publishing %d"%counter
        counter += 1

        msg2send.data = string2send
        msg2send.counter = counter
        pub.publish(msg2send)

        rospy.loginfo(string2send)
        rate.sleep()
        
if __name__ == "__main__":
    rospy.init_node("my_publisher")
    publisher()
    
~~~

Now let's build up the `ex03_subscriber.py`:

We will have the similar definition, imports and structure. The difference will be only in the name of the node, and 
the functions.  

~~~
#!/usr/bin/env python3

import rospy
from ex03.msg import my_message

...

if __name__ == "__main__":
    rospy.init_node("my_subscriber")
    subscriber()

~~~

We will need to add the `subscriber` function:

~~~
def subscriber():
    sub = rospy.Subscriber('ex03_topic', my_message, cb_func)
    rospy.spin()
~~~

During the making of the instance the logic behind the arguments are the same, we need the topic name that we are
listening, the message type, and finally we need a callback function. With `ropsy.spin` we set the node to an infinite
loop until it is shut down. Finally, let's add that callback function as well:
~~~
def cb_func(message):
    string_received = message.data
    counter_received = message.counter
    rospy.loginfo("I received: %d"%counter_received)
~~~

We separate the message's fields into variables, and then we save (and also print to the screen) to logging purposes. 
You should have a script like:
~~~
#!/usr/bin/env python3

import rospy
from ex03.msg import my_message

def subscriber():
    sub = rospy.Subscriber('ex03_topic', my_message, cb_func)
    rospy.spin()
    
def cb_func(message):
    string_received = message.data
    counter_received = message.counter
    rospy.loginfo("I received: %d"%counter_received)    

if __name__ == "__main__":
    rospy.init_node("my_subscriber")
    subscriber()

~~~

Now we rebuild our package again:
~~~
$ cw
$ catkin_make
~~~

Now let's see what we have:
~~~
[Terminal 2]: $ rosrun ex03 ex03_publisher.py

[INFO] [1660037851.769120]: Publishing 0
[INFO] [1660037852.770803]: Publishing 1
[INFO] [1660037853.770901]: Publishing 2
~~~
NOTE: if You have an error message during the execution that says no module ex03 can be found, then You will need
to resource the `.bashrc` file (You can do it with the command or just simply start a new terminal after the 
rebuilding).

Now let's see te messages in a new terminal:

~~~
[Terminal 3]: $ rostopic echo /ex03_topic
data: "Publishing 23"
counter: 24
---
data: "Publishing 24"
counter: 25
---
data: "Publishing 25"
counter: 26
~~~

And finally start the subscriber in a new terminal:
~~~
$ rosrun ex03 ex03_subscriber.py

[INFO] [1660038381.333504]: I received: 175
[INFO] [1660038382.333658]: I received: 176
[INFO] [1660038383.334185]: I received: 177
[INFO] [1660038384.334595]: I received: 178
~~~

![](pics/ex03_pubsub.png)


### Services

We saw how messages are working, but sometimes we need a communication form that implements a request / response 
pattern. This kind of communication can be done within ROS with [Services](http://wiki.ros.org/Services). A service is
defined by a pair of messages which are separated. Important difference (beside the one-to-one pattern) that a service
is blocking type of communication this way it is bes to use when the process behind the communication is fast enough to 
not interfere with other requests or messages. Mostly this kind of communication is the communication with the hardware
(sensor state or actuator state requests etc.) If we need a similar form of communication but the process have a higher 
demand in time then actions can be used better (see in the [next lesson](docs/ROS-Communication-2))

First make a directory to contain all of our service definitions, let's call it `srv`:
~~~
$ roscd ex03
$ mkdir srv
$ cd srv
$ touch my_service.srv
~~~

The definition of a service is very similar to a message (we have a list of arguments in lines with type-name pairs), 
except that here the list of fields will be separated by a "---". The fields that are before this separator will be the
arguments of the request, and the fields after the separator will be response. Also, it is interesting to know that (as
we saw in a previous lesson with the `clear` service) the argument part is optional. Let's make our first service 
definition for a service that can add two integers:

~~~
int64 A
int64 B
---
int64 sum
~~~

It is also important to check the manifest files (`package.xml`) whether is has the following lines uncommented (we 
already have done this):
~~~
...
<build_depend>message_generation</build_depend>
...
<exec_depend>message_runtime</exec_depend>
...
~~~

Similarly, we check the `CMakeLists.txt` to have the following lines (some but NOT all of them are already done):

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
 
add_service_files(          # általunk látrehozott service hozzáadása
   FILES
   my_service.srv           # adjuk hozzá a saját service-ünket
)

...

generate_messages(                       
  DEPENDENCIES
  actionlib_msgs
  std_msgs
)

...
~~~

Now let's check our service:

~~~
$ rossrv show ex03/my_service
int64 A
int64 B
---
int64 sum
~~~

Now let's rebuild our package:
~~~
$ cw
$ catkin_make
~~~

Now let's make the server and client node script in the package:
~~~
$ roscd ex03
$ cd scripts
$ touch srv_server.py
$ touch srv_client.py
$ chmod +x srv_server.py
$ chmod +x srv_client.py
~~~

Now let's make the script of the server node:
~~~
$ nano srv_server.py
~~~

We will have the following (similar to the previous) frame, where we import both the service and the response part of 
the service definition:

~~~
#!/usr/bin/env python3

import rospy
from ex03.srv import my_service, my_serviceResponse

...

if __name__ == "__main__":
    my_server()

~~~

We form the following two functions: 

~~~
def srv_handler(req):
    print("Returning [%s + %s = %s]"%(req.a, req.b, (req.a + req.b)))
    return my_serviceResponse(req.a + req.b)

def my_server():
    rospy.init_node('my_srv_server')
    s = rospy.Service('addTwoInt_srv', my_service, srv_handler)
    print("Ready to add two ints.")
    rospy.spin()
~~~

In `my_server` we initialize our node with name `my_srv_server`. Then we make an instance of `Service` with the service
named `addTwoInt_srv` where the communication will be held, then with the type of the service "messages" which is 
`my_service` and a handler named `srv_handler`. 

In this `srv_handler` we simply print we print out the arguments, and we return the response which will be the sum of
the given arguments.

We should have something like this:

~~~
#!/usr/bin/env python3

import rospy
from ex03.srv import my_service, my_serviceResponse

def srv_handler(req):
    print("Returning [%s + %s = %s]"%(req.A, req.B, (req.A + req.B)))
    return my_serviceResponse(req.A + req.B)

def my_server():
    rospy.init_node('my_srv_server')
    s = rospy.Service('addTwoInt_srv', my_service, srv_handler)
    print("Ready to add two ints.")
    rospy.spin()

if __name__ == "__main__":
    my_server()

~~~

The making of the client node is not much harder. We will have the following frame with these extra things:
- we will import `sys`
- with the imported `sys` we check if the right amount of data is given at the service call (if yes then we start the
request else we exit the execution)

~~~~
#!/usr/bin/env python3

import sys
import rospy
from ex03.srv import my_service

...

if __name__ == "__main__":
    if len(sys.argv) == 3:
        a = int(sys.argv[1])
        b = int(sys.argv[2])
    else:
        print(usage())
        sys.exit(1)
    print("Requesting %s+%s"%(a, b))
    print("%s + %s = %s"%(a, b, my_client(a, b)))

~~~~

We give some advice on the usage if there is a wrong call

~~~
def usage():
    return "%s [a b]"%sys.argv[0]
~~~

And if the request is correct then we are waiting for the server to establish the connection with `wait_for_service`.
When the connection is established we execute the service call and return the response:

~~~
def my_client(a, b):
    rospy.wait_for_service('addTwoInt_srv')
    try:
        myservice = rospy.ServiceProxy('addTwoInt_srv', my_service)
        resp1 = myservice(a, b)
        return resp1.sum
    except rospy.ServiceException as e:
        print("Error: %s"%e)

~~~

You should have something similar to this:

~~~
#!/usr/bin/env python3

import sys
import rospy
from ex03.srv import my_service

def my_client(a, b):
    rospy.wait_for_service('addTwoInt_srv')
    try:
        myservice = rospy.ServiceProxy('addTwoInt_srv', my_service)
        resp1 = myservice(a, b)
        return resp1.sum
    except rospy.ServiceException as e:
        print("Error: %s"%e)

def usage():
    return "%s [a b]"%sys.argv[0]

if __name__ == "__main__":
    if len(sys.argv) == 3:
        a = int(sys.argv[1])
        b = int(sys.argv[2])
    else:
        print(usage())
        sys.exit(1)
    print("Requesting %s+%s"%(a, b))
    print("%s + %s = %s"%(a, b, my_client(a, b)))

~~~

Now let's rebuild the package

~~~
$ cw
$ catkin_make
~~~

and after that try out the nodes:

~~~
[Terminal 1]: $ roscore

[Terminal 2]: $ rosrun ex03 srv_server.py
Ready to add two ints.

[Terminal 3]: $ rosrun ex03 srv.client.py 4 6
Requesting 4+6
4 + 6 = 10
~~~

We can also call the service with the call command:
~~~
$ rosservice call /my_service_name 2 3
sum: 5
~~~

Now we know how to use the two basic communication type the topic based and the service based communication. In the 
[next lesson](docs/ROS-Communication-2) we will see how to use Actions and Nodelets.

### Optional Home Work

1. Make a (publisher) node that can move the turtle:
   1. In square shape (triangle, hexagon)
   2. In spiral shape
   3. The trajectory of the turtle gives back the starting letters of Your name.
2. Make a (subscriber) node that connects to the teleop_key node and when You move the turtle then it writes to the
screen: "I am moving forward", "I am moving backward", "I turn left", "I turn right" according the the messages sent by
teleop_key.


