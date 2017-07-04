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

## Usage

* Localizer `srrg_localizer2d_node`  is compatible with `amcl_pose`
* The ROS wrapper for the planner is still under development

