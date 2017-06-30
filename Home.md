# SPQReL Navigation

Open-source software for Pepper navigation, wrapped for the Naoqi framework efficiently running on Pepper robots.
Includes localization, path planning and obstacle avoidance.

PDF brief report: [A lightweight navigation system for mobile robots](https://github.com/LCAS/spqrel_navigation/raw/master/doc/lightweight-navigation-system.pdf)

The source code repository is https://github.com/LCAS/spqrel_navigation/

This is licensed under the MIT license.

*RoboCup@Home SSPL teams* are very welcome to use this software for RoboCup@Home 2017 competition.
In this case, we require the team to inform us and the RoboCup@Home Technical Committee by sending an e-mail to both mtlazaro@dis.uniroma1.it and tc@robocupathome.org.



## Installation 

### Prepare a specific OpenCV version

**OpenCV** library within **NAOqi C++ SDK** is not ready to use visualization functions such as `cv::namedWindow` or `cv::imshow`.  
Hence, you have to replace the **OpenCV** libraries in **NAOqi C++ SDK** by another version of the libraries in which these functions are implemented.  
The **OpenCV** version of **NAOqi C++ SDK 2.5.5** is 2.4.9, so the first step after installing **NAOqi SDK** is to install OpenCV over the one that NAOqi comes with.


1. Download [**OpenCV 2.4.9**](https://sourceforge.net/projects/opencvlibrary/files/opencv-unix/2.4.9/) and extract it.

2. Compile **OpenCV 2.4.9** from source. The flag D_GLIBCXX_USE_CXX11_ABI=0 must be used for compatibility with **qibuild** and **NAOqi**.
    ```
    cd <path-to-your-opencv-2.4.9>
    mkdir build && cd build
    CXXFLAGS="-D_GLIBCXX_USE_CXX11_ABI=0" cmake -D CMAKE_INSTALL_PREFIX=<path-to-your-naoqi-c++-sdk> ..
    make install
    ```
    Note: If you have CUDA installed, you might encounter a problem when building OpenCV. Best to disable it using by adding `-DWITH_CUDA=OFF` to the `cmake` call above.
    
    Note: you may need to use ```sudo make install``` if you installed naoqi-c++-sdk in a root folder.

### Download the package

Current _stable_ version is tagged v1.0, please use this one.

```
git clone https://github.com/LCAS/spqrel_navigation.git
cd spqrel_navigation/
git fetch origin
git checkout v1.0
```

_Note_: the ```master``` branch will always be under development and may not fully work at any specific time.


### Compile the package

From the main folder (assuming qibuild environment set up accordingly, if it is not, refer to the [qibuild docs](http://doc.aldebaran.com/qibuild/beginner/getting_started.html) for installation and follow the tutorials linked in this page for worktree configuration.)
  ```
  qibuild configure -c <linux|pepper - toolchain name> --release
  qibuild make -c <linux|pepper - toolchain name>
  ```

_Note_: if spqrel_navigaton package is outside the worktree, add the qibuild option ```-w <path_to_worktree>```

## Brief usage tutorial

_Note 1_: maps in ROS format (yaml file + bitmap) are used by this navigation package. Please prepare a map of the environment before executing these tests (e.g., with standard ROS tools, such as gmapping).

_Note 2_: for more settings, please use  ```--help``` option of the programs.


### Usage on Linux machine connected to the robot

* start the localizer:
    ```
    <path_to>/pepper_localizer --map <path-to-your-map.yaml> --use_gui 1 --pip <YOUR_ROBOT_IP>
    ```
    The visualizer shows: the map (grayscale including unknown areas), the laser points (green: points corresponding to elements in the map, blue: points not associated to the ones in the map), the particles (red). 
Robot is supposed to start in (0,0,0) and you'll see particles around this pose at the beginning.

    To set a different initial pose, press key 's' to enable this set-up, then left-click on a point in the map to set initial x,y position, then right-click on a second point to set orientation as the angle between second and first point clicked.

    When robot moves, you'll see particles following the estimation of the filter.


* start the planner:
    ```
    <path_to>/pepper_planner --map <path-to-your-map.yaml> --use_gui 1 --pip <YOUR_ROBOT_IP>
    ```

    The visualizer shows: the map (grayscale including unknown areas), the current pose of the robot (small circle). 
    By pressing key 'd' you can see the distance map, by pressing 'c' you can see the cost map, by pressing 'm' you'll be back to the original map.

    **WARNING**: by default when setting a goal, the robot will move!!!

    To set-up a goal, left-click on the target position. You will see the planned path (if it exists) and the robot starts moving. Key 'p' enable/disable robot motion (by default it is enabled).

    **WARNING**: by default the ExternalCollisionProtectionEnabled is true, so the robot may not move because of this further basic collision avoidance module. To disable this low-level behaviour, you have to 1) allow this option explicitly by using the advanced configuration menu of your robot, 2) use the key 'o' **AT YOUR OWN RISK!!!**


### Usage on the robot

* Upload files

    Cross-compile the code for Pepper and upload binaries (```sdk/bin/pepper_localizer``` and  ```sdk/bin/pepper_planner```) and shared objects (```sdk/lib/lib*.so```) there.
    Note that shared objects should be placed in a directory included in ```LD_LIBRARY_PATH```.
    For example, add ```LD_LIBRARY_PATH=$LD_LIBRARY_PATH:<your_lib_folder>``` in ```.profile``` file on Pepper.

    Upload the map (```<mapname>.yaml``` and  ```<mapname>.png```) you want to use.

* Prepare the robot

    1. Disable autonomous life behavior with [ALAutonomousLife](http://doc.aldebaran.com/2-5/naoqi/interaction/autonomouslife.html?highlight=alautonomouslife) module
    2. Set a Stand posture with [ALRobotPosture](http://doc.aldebaran.com/2-5/naoqi/motion/alrobotposture.html#alrobotposture) module


* Start the localizer on the robot
    ```
    <path_to>/pepper_localizer --map <path-to-your-map.yaml>  --initial_pose_x <X[m]> --initial_pose_y <Y[m]> --initial_pose_theta <Theta[rad]>
    ```
    No GUI is available at this moment for the localizer (see the planner GUI to check the position of the robot).



* Start the planner on the robot
    ```
    <path_to>/pepper_planner --map <path-to-your-map.yaml> 
    ```

* Start the planner GUI on a Linux machine connected with the robot
    ```
    <path_to>/pepper_planner_gui --map <path-to-your-map.yaml> --pip <YOUR_ROBOT_IP>
    ```
    You can now set the goal with the planner GUI as described in the previous section.

* Set a navigation goal without GUI

    To set a goal without the planner GUI, you have to raise the event ```NAOqiPlanner/Goal``` with a vector of 2 float numbers representing X,Y of target position.

    Sample C++ code:
    ```
    FloatVector goal;
    goal.push_back(y);
    goal.push_back(x);
    qi::AnyValue value = qi::AnyValue::from(goal);
    memory_service.call<void>("raiseEvent", "NAOqiPlanner/Goal", value);
    ```

    Note: current version interprets X,Y of a target as pixel position in the map image. This will change in the future to use global meter coordinates.

