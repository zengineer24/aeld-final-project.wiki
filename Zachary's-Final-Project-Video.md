**Overview**
This page provides an overview of Zachary's contribution to the AESD Final Project

**Video Outline**

[Watch Here](https://drive.google.com/file/d/1H38EOGPcqFfl66sbkead7auGXGOpbiNx/view?usp=sharing)

The video demonstrates:
* A brief code overview
* Boot up and login of wifi-sensing raspberry pi
* Application startup
* Receipt of data by home assistant raspberry pi

**Challenges**

My most difficult challenge when implementing this project were:

* The netlink library didn't have great examples or documentation which explained the use of functions which made writing the packet processing code very difficult.

* I made the decision to start my own yocto build from scratch rather than building from the previous repository provided in the class. This led to some initial challenges in figuring out how to setup and configure project by myself and how to properly structure the git repository.

**Lessons Learned**

The most important topics I learned from this project were:

* A solid understanding of yocto and the build process. I submoduled in the various yocto layer repositories, created layers and added recipes to them, and added some overlay files.

* How to setup an mqtt client. The paho mqtt library made the setup simple and it is a very practical interface to use in an IoT setting.

* Agile development is inherently flexible. Due to unexpected challenges in implementation I was unable to complete the temperature sensor portion of the project. While this does disappoint me, one of the principles of Agile I learned in the class was that as long as the software delivered at the end of the sprint is functional, sometimes it is necessary to adapt the sprint plan.