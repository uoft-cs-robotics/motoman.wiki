- Run the following instructions to start MoveIT and RViz GUI Interface 
    - `cd $HOME/motoman_ws && source devel/setup.bash`
    - `roslaunch motoman_hc10_moveit_config moveit_planning_execution.launch sim:=false robot_ip:=192.168.1.31 controller:=yrc1000`
    - Ensure the robot is in "Remote" Mode" using the Pendant 
    - For the robot to perform desired motions, enable the robot joints' motors by running- 
        - `rosservice call /robot_enable "{}"`
    - Now you can either use the RViz GUI to command desired end-effector positions or command them through Python. For example, check out this [example](https://github.com/uoft-cs-robotics/motoman/blob/kinetic-devel/motoman_hc10_moveit_config/scripts/execute_trajectory.py) script. 
        - **Note: This script performs no collision checks be very cautious before running this**
    - If you wish to add obstacles to your planning scene:
        - uncomment [this line](https://github.com/uoft-cs-robotics/motoman/blob/b5adbb4543af349e64d444d1806f79a315accf26/motoman_hc10_moveit_config/launch/moveit_planning_execution.launch#L53)
        - Checkout this [script](https://github.com/uoft-cs-robotics/motoman/blob/kinetic-devel/motoman_hc10_moveit_config/scripts/add_interferences.py) to edit the obstacles that you'd like to add to the planning scene. 


***

- **Known Issues:**
    - Robot controller erroring out with "near singularity error" when executing motions. 
        - This has been recorded in these issues [#3452](https://github.com/moveit/moveit/issues/3452) and [#557](https://github.com/ros-industrial/motoman/discussions/557)
    - time taking too long error:
        ```[ERROR] [1740071630.226121567]: Controller is taking too long to execute trajectory (the expected upper bound for the trajectory execution was 7.037955 seconds). Stopping trajectory.
         [ INFO] [1740071630.226165398]: Cancelling execution for 
         [ INFO] [1740071630.226215557]: Completed trajectory execution with status TIMED_OUT ...
         [ INFO] [1740071630.226299300]: Execution completed: TIMED_OUT
         [ INFO] [1740071630.226699700]: Controller '' successfully finished
         [ INFO] [1740071630.236468498]: ABORTED: TIMED_OUT 
        ```
        - To alleviate this issue, run `rosparam set /move_group/trajectory_execution/allowed_execution_duration_scaling 5.0`
    - The Robot starts moving automatically and may pass through a 'shoulder singularity' when 
        1. You close the terminal where you ran this command `roslaunch motoman_hc10_moveit_config moveit_planning_execution.launch sim:=false robot_ip:=192.168.1.31 controller:=yrc1000` 
            1. This error occurs only when `rosservice call /robot_enable "{}"` has been called. 
        2. You ran `rosservice call /robot_disable "{}"` after running `rosservice call /robot_enable "{}"`
 
        

