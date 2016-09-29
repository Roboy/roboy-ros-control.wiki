**NOTE:** The roboy-ros-control ppa is build for Ubuntu 16.04 (xenial). It is is not available for Ubuntu 14.04 (trusty). ROS jade is not officially supported on Ubuntu xenial, however you can find a full installation of ROS jade [here](https://launchpad.net/~letrend/+archive/ubuntu/ros-jade). Installing roboy-ros-control in the following will automatically install all packages you need, for running the code.
### add the ppas to your apt source list
```
#!bash
sudo add-apt-repository -y ppa:letrend/ros-jade
sudo add-apt-repository -y ppa:letrend/roboy-ros-control
sudo apt-get update
```
### install
```
#!bash
sudo apt-get install roboy-ros-control
```
### symlink to meshes
For gazebo to find the meshes, create a symlink:
```
#!bash
mkdir ~/.gazebo/models
ln -s /opt/ros/jade/share/roboy_models/legs_with_muscles_simplified ~/.gazebo/models/
ln -s /opt/ros/jade/share/roboy_models/arm ~/.gazebo/models/
ln -s /opt/ros/jade/share/roboy_models/plate_with_muscle ~/.gazebo/models/
```