# **Welcome to the Multi_Drone wiki!**
### **Mentors**:Vikrant Fernandes ,Simranjeet Bhangu
**Interns:Sunil Kumar ,Shruti Joshi**
# **Abstract**:
This repository contains necessary files for controlling more than one drone connected in the same network. The drones  can also be made to perform coordinated motion where each drone follows a leader in the network. Several coordinated tasks have been presented and the results are verified by simulations on Gazebo, where certain amount of communication delay between the drones is also considered.
Pluto drones are mounted with esp8266 Wi-Fi module for communication. It is set to AT MODE 3. Each drone in the 
multiple drone network acts as a client. The 
ESP8266, mounted on each drone can operate in three different modes: \
Wi-Fi station(AT MODE 1)\
Wi-Fi access point(AT MODE 2)\
Station and AP both(AT MODE 3)\
Multiple nodes to communicate, localise and control the drones. For each drone in the network, a unique topic is defined. Drone commands are published on this topic while each drone subscribes to it and sets its parameters accordingly. For localization, whycon markers are mounted on each drone. 
Using socket programming, each drone is connected to the server. The drones reach out to the server for commands. Drone commands are published on topic 'drone_command_x' while the sensor values are published on topics 'Sensor_data_x'.