# Overview
The goal of this project is to create an embedded system which can monitor its surroundings and interface with smart home controls. This project will focus on wifi-based occupancy sensing. While beyond the scope of this project, a practical application could be to combine the data with a temperature sensor to automatically turn the home's air-conditioning on or off depending on if there is an occupant in the house.

In designing this project the use of PIR sensors was considered however, they must maintain a line of sight in order to provide accurate results. A channel state information (CSI) mapping implementation was also considered. This method would likely have produced significantly better results and been able to track occupants in specific rooms, however, the implementation would have been quite complex and less focused on embedded system design, a primary goal of this project. This is why a received signal strength indicator (RSSI) implementation was chosen. It balances project complexity with system functionality.


<img width="672" height="300" alt="Final_project" src="https://github.com/user-attachments/assets/1f155271-1c9a-47bc-9c1a-2ab4e28ffdfc" />


# Target Build System
This project uses the Yocto build system for its implementation.
 
# Hardware Platform
The project design will make use of two raspberry pi single board computers. One will be used to run the embedded yocto image and the other will be configured with Home Assistant. These boards and a digital temperature sensor will be ordered from an electronics retailer.

# Open Source Projects Used
[Home Assistant Operating System](https://github.com/home-assistant/operating-system): Apache-2.0 license

[Yocto](https://github.com/yoctoproject/meta-yocto): Default GPLv2 unless explicitly stated

[Paho MQTT C](https://github.com/eclipse-paho/paho.mqtt.c): Eclipse Public License

# Previously Discussed Content
This project will use a circular buffer and the yocto build system which are concepts learned from previous courses.

# New Content
MQTT will be discussed in the current course and used in the project

# Shared Material
While the project won't directly share source code, the circular buffer and kernel driver codebases from previous courses will be referenced for code structure and general logic.

# Source Code Organization
Source code will be accessible from the [Final Project Repository](https://github.com/zengineer24/aeld-final-project)
Yocto repository setup can be accessed from [Final Project Yocto](https://github.com/zengineer24/aeld-final-project-yocto/tree/main)

# Schedule Page
[Project Schedule](https://github.com/users/zengineer24/projects/3/views/1?sortedBy%5Bdirection%5D=asc&sortedBy%5BcolumnId%5D=430085212)

# Student Video Demos
[Zachary](https://github.com/zengineer24/aeld-final-project/wiki/Zachary's-Final-Project-Video)