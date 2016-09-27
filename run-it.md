## with real roboy
```
#!bash
cd path/to/roboy-ros-control
source devel/setup.bash
roslaunch roboy_hardware roboy.launch
```
## with walkTrainer
```
#!bash
rviz &
rosrun roboy_simulation walkTrainer
```
In rviz you can add the walking plugin panel for controlling the simulation.