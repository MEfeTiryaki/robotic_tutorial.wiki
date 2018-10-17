# One Gopigo in Gazebo

"gopigo_sim" package enables you to play with gopigo in Gazebo simulation environment in a open-loop manner. 

To run the simulation "git clone" the latest version of the repository or pull the latest updates in master branch using following 

```bash
# save your previous work in a new branch
git checkout -b my_code
git add -A 
git commit -m "code backup"
# go back to master branch
git checkout master
# clear the changes
git reset --hard
# pull the updates
git pull origin master
```

Later build the "gopigo_sim" using catkin build and source devel/setup.bash. Finally, you should be able to run the Gazebo simulation using

```
roslaunch gopigo_sim sim.launch
```
Have Fun!!!


