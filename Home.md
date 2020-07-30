# Raspberry Pi Setup and Configuration

### 1. Download the Ubuntu MATE image

Open your web browser and go to the [Ubuntu MATE for Raspberry Pi website](https://ubuntu-mate.org/raspberry-pi/). Click the button marked ‘Download Ubuntu MATE’. A new page will load asking you to choose your architecture. Select 'Raspberry Pi 64-bits' and choose the last version (i.e. 20.04 LTS Focal Fossa).

### 2. Write the Ubuntu MATE image 

First, extract your .xz file with the following command. It may take some time.

```
unxz rpi_ubuntu.img.xz
```

After, use Raspberry PI Imager to format your SD card, then select your image file and write it to the micro SD card. Again, it's going to take some time.

### 3. Set up Ubuntu MATE

Eject the micro SD card safely from your computer then insert it in your Raspberry Pi.

Next, connect the power cable, keyboard, mouse and monitor to the Raspberry Pi. Ubuntu MATE setup will now launch. Choose your language, location, etc. Next, Ubuntu MATE will ask you to set a username and password.

Once setup is complete, the Ubuntu MATE desktop will load. 

The version of Ubuntu MATE you have now installed may not be fully up-to-date. To check if this is the case, go to System > Software Updater. 

The system will now scan for updates. A box will appear stating ‘Updated software has been issued since Ubuntu x.04 was released. Do you wish to update?’. Click ‘Install Now’ to update your system.

If for some reasons, you struggle with no wifi connection, unattented-upgr error, just reboot your Pi.

### 4. Enable SSH server on your Raspberry Pi

Just install the ssh package : sudo apt install ssh. Then, ssh is automatically enabled. To find your ip address, use ifconfig command from net-tools package (sudo apt install net-tools).  

### 5. Install ROS distribution

Go on : http://wiki.ros.org/noetic/Installation

Noetic is the latest distribution of ROS. Select Ubuntu platform which support Ubuntu Mate Focal. Then follow the instructions of the wiki. During the installation section, instead of choosing 'Desktop-Full Install' as recommended, select 'Desktop Install'. The installation will take some time.

Once done, complete the first ROS tutorial in order to create the ROS Workspace with catkin : http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment

Then update ~/.bashrc file to source your environment automatically. At the end, add these lines :

```
#Set ROS Noetic
source /opt/ros/noetic/setup.bash
source ~/catkin_ws/devel/setup.bash
```

Note that the whole ROS installation procedure is exactly the same for another platform such as your development laptop on Ubuntu for example.

### 6. Test the installation with a simple package

To verify that all are correctly installed, let's try to use the turtlesim package. turtlesim is a pre-installed package from ROS. 

First, open a terminal and run the ROS core :

```
$ roscore
```

The, open another terminal and start the turtlesim node :

```
$ rosrun turtlesim turtlesim_nodre
```

A window will appear. And in a last new terminal, start the node that control the turtle with the keyboard.

```
$ rosrun turtlesim turtlesim_teleop_key
```

Now you can move the turtle with arrow keys. 

### 7. Useful ROS Commands overview

This section show the most important ROS commands to getting started quickly with ROS.

To install a specific ROS package :

```
$ sudo apt install ros-noetic-PACKAGE
```

To find available packages :

```
$ apt search ros-noetic
```

To go in your workspace (~/catkin_ws/devel) :

```
$ roscd
```

To compile your workspace :

```
~/catkin_ws$ catkin_make
~/catkin_ws$ source devel/setup.bash
```

To create a package :

```
~/catkin_ws$ catkin_create_pkg <name> <dependancies...>
```

To run the ROS core :

```
$ roscore
```

To start a node :

```
$ rosrun <package> <node>
```

To launch several nodes (and the core incidentally) :

```
$ roslaunch <package> <launch file>
```

To list active topics :

```
$ rostopic list
```

To listen a topic :

```
$ rostopic echo /topic_to_listen
```

To publish in a topic :

```
$ rostopic pub /topic_whre_to_publish <msg type>
```

For the latest parameter, use the tab key to find automatically the message type and complete the message template.

To list the active nodes :

```
$ rosnode list
```

To show the data structure of a message :

```
$ rosmsg show <your message>
```

For more information on how to install ROS, ROS commands, and available packages, go to the ROS wiki page : http://wiki.ros.org/

### 8. Configure the Pi as a wireless access point

TO DO