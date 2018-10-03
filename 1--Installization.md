# ROS
To install ros you can follow official tutorial or below instruction.

Add the sources and set the key
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list' 
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
```
Update and install
```
sudo apt-get update
sudo apt-get install ros-kinetic-desktop-full
```
It may take some time to install it. Be patient!!

After installing run the below commend one by one.
```
apt-cache search ros-kinetic
sudo rosdep init
rosdep update
sudo apt-get install python-rosinstall python-rosinstall-generator python-wstool build-essential
```

Now you source the ROS environment. Launch your ".bashrc" with superuser privilege
```
sudo gedit ~/.bashrc
```
then add following line to the bottom of the document.
```
source /opt/ros/kinetic/setup.bash
```
save and close the .bashrc and source your .bashrc
```
source ~/.bashrc
```

# Catkin 
By installing ROS, you have already installed catkin_make, an early ros_build system. However there is a newer version with more advance functionalities. To install it, first copy following to the your terminal. 
```
 sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'
 wget http://packages.ros.org/ros.key -O - | sudo apt-key add 
```
Then install catkin tools using below script.
```
sudo apt-get update
sudo apt-get install python-catkin-tools
```

# Git

```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install git
```

# OpenCV2

# Terminator (optional)
# Atom (optional)