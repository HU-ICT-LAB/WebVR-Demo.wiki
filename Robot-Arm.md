## Introduction
In this VR project we wanted to add a robot arm to our game. This will give the project a link from the virtual world to the real world with real hardware, which grants a more exciting experience for the upcoming students that want to study IT on the Hogeschool Utrecht. Our project is evolved around giving new students an introduction to each major of the IT study. One of the majors is TI, this involves lots of programming with hardware and sensors, so the robot arm would be a perfect fit and representation for TI. 

The robot arm that will be used is the UR3. UR stands for Universal_robots, it is a Danish manufacturer of smaller flexible industrial collaborative robot arms. UR has a series of different robots going from UR3 to UR10, where the UR3 is the smallest robot arm:

![](https://cdn.discordapp.com/attachments/892410436081831986/917423128941064192/UR3-robot1.png)

The robot arm is made out of 7 different parts, to start of with the base(1), this is attached to the object where the robot stands on. The shoulder(2) can rotate the entire arm 360 degrees. The upper arm(3) that is attached to the shoulder, this part rotates on a different axis than the shoulder, it can also rotate 360 degrees, but mostly will find collision with the object the arm is standing on when it tries to rotate 360 degrees. The next part is the forearm(4), this rotates on the same axis as the upper arm, which reconstructs an elbow together with the upper arm. The other 3 are wrists(5-7), these are made for precision and perfect accuracy. The robot itself can hold up to 3kg, weighs 11kg and has a reach of 50cm.

## Using the robot
There are several ways to control the robot, first and foremost with its own control panel. The arm gets delivered with a control panel, this panel makes it able to manually control it, or to run a script on the robot. It's a device that directs the sensors and servo's inside the robot and can communicate with external software. Running scripts will be managed by the control panel. Those scripts have to be send via internet, the robot has an ip adres to send commands and scripts to from external software. A simple script made specificly for the UR robot is UR Script, a selfmade programming language to control the arm. Another way to control the arm is through ROS, the Robot Operating System. It is an operating system that supports all kinds of robots and offers a lot of possibilities. 

## UR Script
UR Script is a programming language for the UR robot series. The language is based on Python so most syntax is quite similar. Most of the UR Script usage is through the built-in functions linked in the [UR Script manual](https://s3-eu-west-1.amazonaws.com/ur-support-site/61791/scriptManual.pdf). All the functions have a small description on what they should do. This is one of the ways to build a script. For more comprehensive tasks and data reading this way of making scripts works, but it will cost alot of time to program it yourself. There are also not a lot of UR Scripts out on the internet since most companies that use the UR robot will use pre-made software. 

## ROS
The Robot Operating System, or ROS, is free and open source software that defines components, interfaces and tools for building advanced robots.
Most robots are made up of actuators, sensors and control systems. ROS helps developers to quickly build these components and then easily connect them using ROS tools. ROS will generate messages that can be easily visualized, those files are called BAG files. This makes testing much easier.

In our project we want to link the UR3 Robot to the VR headset. Since we use MQTT for linking external data the to headset, we want to use a format that supports the MQTT terms and preferably a format that we are familiar with. Luckily ROS has a lot of extensions to work with, Python is one the implemented coding languages we can work with. Therefore we will use rospy.
Rospy is a pure Python client library for ROS, the rospy client API enables Python programmers to quickly interface with ROS. The design of rospy is based around the implementation speed by the programmer. This way algorithms can be quickly prototyped and tested within ROS. It is an ideal library for non-critical path code, such as configuration and initialization code. 
In order to make your ROS work with python you need to initialize two parts.

1.	Configure the PYTHONPATH, this is needed to make use of Python. If you use other ROS Packages in the code, you need to dynamically load their libraries into your path, this way you can import the packages.

2.	Initializing your ROS Node, a node is a process that performs computation. Nodes are combined together into a graph and communicate with one another. These nodes are meant to operate at a fine-grained scale, a robot control system will usually consist of many nodes. You can call a node a script of computation.

# Current implementation

Currently we use the socket connection provided by the robot arm. Using a python file we can send URScript commands to the robot arm, which will be executed when it receives those. The python file in question is: ```/tardis-world/scripts/communication.py```. This script connects with the mqtt broker and waits for a command. When it receives a command it checks if it knows a compatable action and executes if one is found. The current actions implemented are:<br>
- move_up
- move_down
- move_forward
- move_backward
- move_left
- move_right
- move_open
- move_close

All movement is done with increments of 5 centimeters, except for the gripper, the gripper fully opens or fully closes.
Because the gripper is not supported by URScript over sockets by default we need to send some more data. We need to send the URScript code for controlling the gripper as well, this data is present in: ```/tardis-world/scripts/Gripper.script```. We send this entire file and attach the comment if we want to open or close the gripper at the end.

```
 s.send((" movej(pose_trans(get_forward_kin(), p[0, 0, -0.05, 0, 0, 0]), a=1.2, v=1.05, t=0, r=0)"+"\n").encode("utf8"))
```
Above is an example of how we send the move_up command. movej moves the robot arm to a certain location in the tool-space. As we just want to change the current location we first request that using:```get_forward_kin()```, we can then apply our position change on that ```p[0, 0, -0.05, 0, 0, 0]``` (x position, z position, y position, x rotation, z rotation, y rotation) using the ```pose_trans()``` function. We substitute these into movej, and set some speed and acceleration parameters (a=acceleration, v=velocity). We the encode the message and send it over the socket using socket.send().

Once the robot has recieved our URScript code it will run and execute it.


