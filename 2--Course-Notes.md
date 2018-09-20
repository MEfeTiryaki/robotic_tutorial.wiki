

# ROS Warm up
Launch a terminal and type
```
roscore
```
Then open two more terminals and type followings in each
```
rosrun  turtlesim turtlesim_node
```
```
rosrun turtlesim turtle_teleop_key
```
Launch another terminal and check the existing nodes using
```
rosnode list
```
for detailed overview of the node 
```
rosnode info {node_name}
```
finally you can also use rqt UI to see these information
```
rosrun rqt_graph rqt_graph 
``` 

# ROS Msg/Srv
First, let's check the existing topics and services
```
rostopic list
```
```
rosservice list
```

# Catkin tools and Git
first create a catkin workspace
```
 cd ~
 mkdir catkin_ws
 mkdir catkin_ws/src
```
initilize your workspace
```
cd ~/catkin_ws
catkin init 
```
clone our git repository
```
git clone git@github.com:Sadetra/robotic_tutorial.git
```
Then build it 
```
catkin build robotic_tutorial
```
