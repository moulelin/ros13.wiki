<<<<<<< HEAD
![](docs/pics/LOGOS.png)

[[_TOC_]]
=======
>>>>>>> fb350a4 (docs)

## What is ROS and why are we using it?

[ROS](https://www.ros.org/) is the mozaik word that stands for Robot Operating System. ROS is a meta OS that allows us 
to use a huge variety of libraries and tools that can potentially help our work when programming robots. It is 
stewarded by the  [Open Robotics foundation](https://www.openrobotics.org/) and exists over 10 years.
This open source platform has a [worldwide community](https://www.ros.org/blog/community/) with many researchers,
robot enthusiast and constantly growing number of industrial partners.

[<img src="pics/video_ROS.png">](https://vimeo.com/639236696?embedded=true&source=vimeo_logo&owner=15710607)

ROS is a meta OS (middleware) that means it needs an operating system to run on, but all the tasks needed to be done
is performed by it. Tasks like:
- Timing
- Loading data
- Monitoring
- Hardware management
- Low level tool management
- Message handling between tasks
- Package management
- Widely used functions that are already implemented

### Advantages
Advantages as infrastructure:
- Lower development time (lots of functions are already implemented)
- A non-ROS based system + standardized code = ROS system
- Has a [global Community](https://www.ros.org/blog/community/)
- In use by many educational/research/industrial facilities
- Multi-domain
- Multi-platform (Linux mainly, but Windows and macOS is also usable with conditions. With micro-ROS embedded platforms
also.)
- Open source
- Commercial Friendly
- Industry Support (ROS2)
  (more detail [here](https://www.ros.org/blog/why-ros/))

Advantages during programming:
- Reusable codes (Developer can download already implemented functions, this way only the focussed functionality is
needed to be implemented.)
- Communication based programming (Communication of connected ROS units (nodes) on the network is not restricted to
hardware specifics. Development of distributed systems and external intelligence is also possible.)
- Multiple tools for easy development (multiple debugging, 2D and 3D visualization tools)
- Ecosystem making (ROS provides a common platform not only for programmers, but also for software vendors and robot 
builders thus enabling closer collaboration between different sectors. Since everyone thinking in the same system, the 
development of integrated projects is simplified.)

### Main drawbacks
- Constantly evolving (package compatibility issues may occur)
- Security deficits
- Not optimized code (lower performances, bigger sizes)
- Low support on not Linux based systems (but improving trend is observable)

### Community
The community is also organizing on-line and in person events, where people interested in robotics can share knowledge
and connect from beginner level to specialists.

The [community](https://www.ros.org/blog/community/) also has Sister Organizations like:
- [The Autoware Foundation](https://www.autoware.org/) - Support of open source projects enabling self-driving mobility.
- [F1 Tenth](https://f1tenth.org/) - To foster interest, excitement, and critical thinking about the increasingly 
ubiquitous field of autonomous systems.
- [microROS](https://micro.ros.org/) - Bridging the gap between ROS and embedded systems.
- [MoveIt](https://moveit.ros.org/) - Set of ROS packages for forward and inverse kinematics and planning using ROS.
- [NAV2](https://navigation.ros.org/) - Seeks to find a safe way to have a mobile robot move from point A to point B.
- [OpenCV](https://opencv.org/) - Open source computer vision and machine learning software library
- [Open Robotics](https://www.openrobotics.org/) - Works with the global ROS community to create open software and 
hardware platforms for robotics including ROS 1, ROS 2, the Gazebo simulator, and the Ignition simulator.
- [PX4](https://px4.io/) - Open source flight control software for drones and other unmanned vehicles.
- [ROS Industrial](https://rosindustrial.org/) - Open-source project that extends the advanced capabilities of ROS 
- software to industrial relevant hardware and applications.\

Most working groups are accepting new members.

In this lecture series we will use ROS Noetic Ninjemys distribution, and we show some hints to setting up Your system.
We recommend the usage of a Linux based operating system (Ubuntu 20.04 (Focal)) but also some other options can be seen
at the [Installation Guide](InstallationGuide) with their advantages and limitations.

From the next lecture we will suppose that You have(hints in the [Installation Guide](InstallationGuide)):
- ROS Noetic Ninjemys
- Compatible OS
- Compatible text editor or programming IDE

### Basic concepts
- **ROS**</br>
ROS provides the functionality you would expect from an operating system. Let's look at it as the glue between our 
modules, responsible for the interfaces.
- **Master**</br>
It acts as a name server and provides the connection and messaging between nodes.
- **Node**</br>
The smallest executable unit of ROS. It is recommended to implement each functionality in a separate node with strive 
for reusability.
- **Package**</br>
A basic unit of ROS. Development within ROS is held on a package basis. Defines dependencies and contains the launch 
files needed for the start.
- **Metapackage**</br>
It includes packages for the same purpose. For example, the Navigation metapackage contains several different
navigation packages that work in different ways.
- **Message**</br>
Nodes are sending or receiving messages. The message is the basis of communication between nodes.

![](pics/messagetypes.png)

- **Topic**</br>
The topic denotes the specific "channels" between the nodes in the connection. Nodes post their messages to topics.
- **Publish and Publisher**</br>
Publish means to send a messages to a topic. We call a node as a Publisher, that provides the data.
- **Subscribe and Subscriber**</br>
Subscription means listening to data in a topic. We call a node as a Subscriber, that reads the data.

![](pics/topic.png)


- **Service**</br>
A service is a synchronous two-way communication between a Service Server and a Service Client. A service receives a 
request at its input and sends a message in response at its output.
- **Service Server**</br>
A Service Server is a node in service based communication that provides the service.
- **Service Client**</br>
During service communication, the Service Client sends the request to the Service Server.


![](pics/service.png)

- **Action**</br>
Action is the asynchronous two-way version of communication. It is recommended for longer response times or when the
response itself is longer. Until the final result is reached, the continuous sending of partial results is possible.
- **Action Server**</br>
The acton server receives the target value as input and the continuous feedback and sends the final result as output.
- **Action Client**</br>
The action client sends out the target value and receives on its input the action server continuous feedback from the 
action server and waits for the result.


![](pics/action.png)

- **Parameter**</br>
Variable parameters used in nodes. Variables initialized with default values, their values can be read and set.
- **Parameter Server**</br>
When a parameter is called in a package, it is registered on a parameter server, which is loaded on the master.
- **Catkin**</br>
Catkin is one of the ROS's build systems. It is based on the CMake (Cross Platform Make) command and builds the 
environment defined in the CMakeList.txt file.
- **ROS Build**</br>
A Pre-Catkin build system. Less used nowadays, mostly replaced by Catkin.
- **roscore**</br>
This command starts the ROS Master.
- **rosrun**</br>
Command for starting one ROS node.
- **roslaunch**</br>
Command for starting a launch file that can start multiple nodes.
- **bag**</br>
The data created during a run can be saved in .bag files.

For each of these types of communication, the Master plays a key role, regardless of whether the individual nodes are
running on the Master or not. Each node sends the necessary information to the master.
- Name of the node
- Which topic to use (for publishing or subscribing)
- What kind of messages are expected or are sent

The individual nodes do not even know about each other. Only the existence of the message and the mediating topic are
relevant. The existence of the sending node or the receiving node is of no interest to the nodes involved in the
communication.

![](pics/schematic.png)


