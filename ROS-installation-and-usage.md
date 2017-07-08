# ROS installation and usage

Tested on Ubuntu 16.06 and ROS Kinetic. It may work with other version.

## Build

The easiest way to build the package is to put or link the spqrel_navigation package
in your catkin workspace. Example:

```
$ cd <your_catkin_ws>/src
$ ln -s <spqrel_navigation_dir> .
```
Then, compile the workspace

```
$ cd <your_catkin_ws>
$ catkin_make
```

## Installation for ROS from binary package

The ROS kinetic version is released as a Ubuntu Package for Ubuntu Xenial 16.04LTS amd64 and can be installed with `sudo apt-get install ros-kinetic-spqrel-navigation` after the L-CAS repository has been enabled with these three steps:

1. Enable the generic ROS repositories (only if you haven't done so previously): Accomplish all the steps under `1. Installation` http://wiki.ros.org/kinetic/Installation/Ubuntu#Installation.
1. Enable the L-CAS public repositories:
   1. Add the L-CAS public key to verify packages: 

      ```curl -s http://lcas.lincoln.ac.uk/repos/public.key | sudo apt-key add -```
   1. Add the L-CAS repository: 

      ```sudo apt-add-repository http://lcas.lincoln.ac.uk/ubuntu/main```
1. update your index: 

   ```sudo apt-get update```




## Usage

* Localizer `srrg_localizer2d_node`  is compatible with `amcl_pose`
* The ROS wrapper for the planner is still under development

