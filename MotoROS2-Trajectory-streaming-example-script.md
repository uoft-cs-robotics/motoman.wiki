These instructions have been tested for ROS2 foxy, HC10DT, smart pendant, and YRC1000 micro system. 

## Setup microROS server 
Ensure the robot is set in "Remote mode" using the Smart pendant and start a docker container with microROS agent. If the agent agent_ip_address, agent_port_number parameters were set right in the motoros2_config.yaml file, motoros2 server will start automatically with this command. 

```
docker run \
  -it \
  --rm \
  --name motoros2_docker \ 
  --net=host \
  microros/micro-ros-agent:foxy \
    udp4 \
    --port 8888
```

- open a terminal inside the container

```
docker exec -it motoros2_docker bash
```

Inside the container, if you run this command, you should see at least \joint_states and \tf topics. 
```
ros2 run topic list
``` 

Now, lets build the client ROS2 packages to be able to stream joint trajectory commands. 

```
cd ~
mkdir ~/colcon_ws/src -p 
cd  ~/colcon_ws/src

git clone \
  -b master \
  https://github.com/yaskawa-global/motoros2_client_interface_dependencies.git 

cd  ~/colcon_ws

vcs import \
  --input src/motoros2_client_interface_dependencies/source_deps.repos \
  src/

# check build dependencies. First update databases
sudo apt update
source /opt/ros/foxy/setup.bash
rosdep update --rosdistro=$ROS_DISTRO

rosdep install \
  --from-paths $HOME/colcon_ws/src/ \
  --ignore-src \
  --rosdistro $ROS_DISTRO

colcon build \
  --packages-up-to motoros2_client_interface_dependencies \
  --cmake-args -DCMAKE_BUILD_TYPE=Release
```

If there were no errors, activate workspace 
```
source $HOME/colcon_ws/install/local_setup.bash
``` 

- Now enable robot motion which will also turn on the robot's servos' 
```
ros2 service call /start_traj_mode motoros2_interfaces/srv/StartTrajMode {}
```

- Now run the script to stream trajectory that can be found [here](https://github.com/uoft-cs-robotics/motoman/tree/kinetic-devel/motoman_hc10_moveit_config/scripts/test_ros2.py)
```
python3 test_ros2.py
```

