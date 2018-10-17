# One Gopigo in Gazebo

"gopigo_sim" package enables you to play with gopigo in Gazebo simulation environment in a open-loop manner. 

To run the simulation "git clone" the latest version of the repository or pull the latest updates in master branch using following 

```bash
cd ~/catkin_ws/src/robotic_tutorial
# save your previous work in a new branch
git checkout -b my_code
git add -A 
# if you are commiting something first time, it will ask your email and github name. Read instructions in the terminal carefully
git commit -m "code backup"
# go back to master branch
git checkout master
# clear the changes
git reset --hard
# pull the updates
git pull origin master
```

Then set the catkin build config for c++14
```
cd ~/catkin_ws
catkin config -DCMAKE_BUILD_TYPE=Release -G"Eclipse CDT4 - Unix Makefiles" -DCMAKE_CXX_COMPILER_ARG1=-std=c++11
```
And build
```
cd ~/catkin_ws
catkin build gopigo_sim 
source devel/setup.bash
```
Finally, you should be able to run the Gazebo simulation using

```
roslaunch gopigo_sim sim.launch
```
If you are running gazebo first time it will take some minutes the Gazebo to download models from the internet. 

You can run move_gopigo.py in another terminal end move your robot.
```bash
rosrun gopigo_control move_gopigo.py
```
 
Have Fun!!!


