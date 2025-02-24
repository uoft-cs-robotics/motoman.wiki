Welcome to the motoman wiki! Here you will find links to the wiki for the Yaskawa HC10DT robot + YRC1000micro + a smart pendant to perform- 
- [Joint trajectory streaming](https://github.com/uoft-cs-robotics/motoman/wiki/Streaming-Joint-Space-Trajectories) 
- [visualizing the HC10DT robot in RViz during motion](https://github.com/uoft-cs-robotics/motoman/wiki/Visualizing-HC10DT-in-RViz)
- [MoveIT with the HC10DT robot](https://github.com/uoft-cs-robotics/motoman/wiki/Motion-Planning-with-MoveIT-and-HC10DT) 
- [Instructions to Install MotoROS2 for HC10DT](https://github.com/uoft-cs-robotics/motoman/wiki/MotoROS2-installation-for-HC10DT---Smart-Pendant---YRC1000-micro)
- [Joint trajectory streaming via ROS2](https://github.com/uoft-cs-robotics/motoman/wiki/MotoROS2-Trajectory-streaming-example-script) 


## Prerequisites 
- ROS1 installed computer. 
- Static IP setup in the computer to be in the same subnet of the robot. 
    - See [here](https://knowledge.motoman.com/hc/en-us/articles/4405490891543-Understanding-Network-Settings) to find the IP of the robot controller 
- LAN connection between ROS1 computer and the YRC1000micro robot controller
- clone the repository and compile the ros package 
    - `mkdir -p $HOME/motoman_ws/src && cd $HOME/motoman_ws/src`
    - `git clone https://github.com/uoft-cs-robotics/motoman && cd $HOME/motoman_ws`
    - `catkin_make`

   
