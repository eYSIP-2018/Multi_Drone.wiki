**Robot Operating System** is used to run multiple scripts simultaneously. Processing takes place in nodes that may receive, post and multiplex sensor, control, state, planning, actuator and other messages. Computations are performed in processes called nodes. The nodes communicate with one another using streaming topics, RPC services, and the Parameter Server. Several nodes run together to control a robotic system.For example, one node reads sensor values of the drone, one Node controls the drone's PID, one node performs localization, one node performs path planning, and so on. A ROS node is written with the use of a ROS client library, such as roscpp or rospy. 
### Multiple Drone Control using ROS
Various nodes running together to control a system of multiple drones are:
1.  Multi_Drone>plutoserver>launch>whycon_usb_init.launch  : The camera image is processed and whycon markers are identified in this script.
2.  Multi_Drone>plutoserver>scripts>data_via_rosservice.py : This script  
3.  Multi_Drone>plutodrone>src>PlutoNode                   : 
4.  Multi_Drone>plutoserver>scripts>multi_drone_control.py : This script uses threads to control multiple drones.