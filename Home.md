Welcome to the motoman wiki! Here you will find links to the wiki for the Yaskawa HC10DT robot + YRC1000micro + a smart pendant to perform- 
- joint trajectory streaming 
- visualizing the HC10DT robot in RViz during motion 
- MoveIT with the HC10DT robot 


## Prerequisites 
- ROS1 installed computer. 
- Static IP setup in the computer to be in the same subnet of the robot. 
    - See [here](https://knowledge.motoman.com/hc/en-us/articles/4405490891543-Understanding-Network-Settings) to find the IP of the robot controller 
- LAN connection between ROS1 computer and the YRC1000micro robot controller
- clone the repository and compile the ros package 
    - `mkdir -p motoman_ws/src && cd motoman_ws/src`
    - `git clone https://github.com/uoft-cs-robotics/motoman && cd ..`
    - `catkin_make`

   
