- Run the following instructions to start actionlib server that takes in Joint Trajectory commands 
    - `cd $HOME/motoman_ws && source devel/setup.bash`
    - `roslaunch motoman_hc10_support load_hc10dt.launch`
    - In a new terminal, `roslaunch motoman_hc10_support robot_interface_streaming_hc10dt.launch robot_ip:=192.168.1.31 controller:=yrc1000`
    - For the robot to perform desired motions, enable the robot joints' motors by running- 
        - in a new terminal, `rosservice call /robot_enable "{}"`
    - As an example to stream joint trajectories, run this [script](https://github.com/uoft-cs-robotics/motoman/blob/kinetic-devel/motoman_hc10_moveit_config/scripts/stream_trajector.py), 
        - `cd $HOME/motoman_ws/src/motoman/motoman_hc10_moveit_config/scripts`
        - `python3 stream_trajectory.py`
***

- **Known Issues:**
    - Robot controller erroring out with "near singularity error" when executing motions. 
        - This has been recorded in these issues [#3452](https://github.com/moveit/moveit/issues/3452) and [#557](https://github.com/ros-industrial/motoman/discussions/557)
    - The Robot starts moving automatically and may pass through a 'shoulder singularity' when 
        1. You close the terminal where you ran this command `roslaunch motoman_hc10_support robot_interface_streaming_hc10dt.launch robot_ip:=192.168.1.31 controller:=yrc1000`
            1. This error occurs only when `rosservice call /robot_enable "{}"` has been called. 
        2. You ran `rosservice call /robot_disable "{}"` after running `rosservice call /robot_enable "{}"`
 
        

