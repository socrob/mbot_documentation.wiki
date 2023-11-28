This is a quick guide (sorry not much time for now). It is meant to serve as a training for getting into the dynamixel hardware.

- [dynamixel repo](https://github.com/socrob/dynamixel_motor)
- [cyton gamma 1500 driver](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/mbot_drivers/tree/kinetic/cyton_gamma_1500_driver)
- [one motor launch file test](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/mbot_drivers/blob/kinetic/cyton_gamma_1500_driver/ros/launch/one_motor_test.launch)
- [position and trajectory controller launch file](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/mbot_drivers/blob/kinetic/cyton_gamma_1500_driver/ros/launch/position_trajectory_controller.launch)
- [old dante issue created when the arm driver was developed](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/isr_monarch_robot/issues/10)

The following snippet allows you to interact with the motor using dynamixel motor api

```
from dynamixel_driver import dynamixel_io
arm = dynamixel_io.DynamixelIO('/dev/ttyUSBrobai','1000000')
arm.get_feedback(4)
```