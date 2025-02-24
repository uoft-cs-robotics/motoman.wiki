After the MotoROS2 installation relase from [here](https://github.com/yaskawa-global/motoros2/releases). Edit the motoros2_config.yaml to set the right agent_ip_address, agent_port_number. After editing, verify the file using - 
```
cd /path/to/motoros2/config
yamllint -s . && echo "all ok"
```


Instructions to install MotoROS2 to your robot and controller can be found [here](https://github.com/Yaskawa-Global/motoros2?tab=readme-ov-file#installation). In this page, you will find additional information to follow the instructions for HC10DT + Smart Pendant + YRC1000micro system. 


### Installing MotoROS2 out file

Place the `.out` (main binary), `.yaml` (configuration), and `.dat` (I/O names) files on an external storage device: Compact Flash (CF), Secure Digital (SD), and USB sticks can be used depending on the controller model.
Insert the storage device into the robot's programming pendant. 

**Since we are using the smart pendant** - [Menu] -> [System Settings] -> Classic Interface to get into *Normal Operation Mode* 

If the controller is configured with the Functional Safety Unit (FSU), then `SAVE DATA CRC CHECK FUNC (FSU)` must be temporarily disabled during the installation procedure.

Turn on the robot controller to enter *Normal Operation* mode.

In *Normal Operation* mode:

 1. upgrade to *SAFETY* security level by touching `[System Info]`→`[Security]` (Password is not all 5s, it is given in an enveloppe titled - Collaborative Robot Password Agreement)

 1. touch `[Setup]`→`[Function Enable]`
 1. navigate to `SAVE DATA CRC CHECK FUNC (FSU)`
 1. set this feature to `INVALID`. Note: To be able to edit this, you should be in "teach mode" and not "remote mode". We would have been in "remote mode" to turn on the classic interface, now set it to "teach mode" 
 1. turn off the robot controller

To get into *Maintenance Mode* with the smart pendant, from the smart pendant interface, [Menu] -> [System Settings] -> Classic Interface. Here press "special mode" -> "maintenance mode".  

In *Maintenance* mode:

 1. upgrade to *MANAGEMENT* security level by touching `[System Info]`→`[Security]` (default password is all `9`'s)
 1. touch `[MotoPlus APL]`→`[Device]` to select CF, SD, or USB memory type
 1. touch `[MotoPlus APL]`→`[Load (User App)]` to select and load the `mr2_*_*.out` file
 1. touch `[MotoPlus APL]`→`[File List]` and verify that MotoROS2 was properly installed and no other MotoPlus applications are currently loaded on the controller
 1. (YRC1000[micro] only): touch `[File]`→`[Initialize]` and select `USER DEFINED FILES`
 1. (YRC1000[micro] only): select `SRAM RAM DRIVE` and initialize it
 1. rotate the pendant key-switch (upper left of pendant) fully counter-clockwise into `TEACH` mode
 1. reboot the robot controller into regular mode

In *Normal Operation* mode:

 1. you will get alarm `8013 [0] Missing MotoROS2 cfg file`.
 touch `[RESET]` to clear the alarm
 1. upgrade to *MANAGEMENT* security level by touching `[System Info]`→`[Security]` (default password is all `9`'s)
 1. touch `[PARAMETER]`→`[S2C]` and set the following parameters:
     1. `S2C541 = 0`
     1. `S2C542 = 0`
     1. `S2C1102 = 2`
     1. `S2C1104 = 2`
     1. `S2C1117 = 1` (DX200 only)
     1. `S2C1250 = 1`
     1. `S2C1402 = 3`

 If a custom INFORM job will be used:

 1. touch `[EX MEMORY]`→`[Load]`
 1. cursor to `JOB` and press `[SELECT]`
 1. cursor to your job file and press `[SELECT]` then `[ENTER]`

#### YRC1000 and YRC1000 micro

 1. touch `[EX MEMORY]`→`[Load]`
 1. cursor to `USER DEFINED FILES` and press `[SELECT]`
 1. cursor to `motoros2_config.yaml` and press `[SELECT]` then `[ENTER]`




