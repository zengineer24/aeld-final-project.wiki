# Overview
The goal of this project is to create an embedded system which can monitor its surroundings and interface with smart home controls. This project will focus on wifi-based occupancy sensing and ambient indoor temperature sensing. While beyond the scope of this project, a practical application could be to combine the data from the two sensors to automatically turn the home's air-conditioning on or off depending on if there is an occupant in the house.

In designing this project the use of PIR sensors was considered however, they must maintain a line of sight in order to provide accurate results. A channel state information (CSI) mapping implementation was also considered. This method would likely have produced significantly better results and been able to track occupants in specific rooms, however, the implementation would have been quite complex and less focused on embedded system design, a primary goal of this project. This is why a received signal strength indicator (RSSI) implementation was chosen. It balances project complexity with system functionality.

# Target Build System
This project uses the Yocto build system for its implementation.
 
# Hardware Platform

# Open Source Projects Used

# Previously Discussed Content

# New Content

# Shared Material

# Source Code Organization

# Schedule Page
[Project Schedule](https://github.com/users/zengineer24/projects/3/views/1?sortedBy%5Bdirection%5D=asc&sortedBy%5BcolumnId%5D=430085212)
