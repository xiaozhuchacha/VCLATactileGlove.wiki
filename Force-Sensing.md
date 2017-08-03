This page provides the introduction and the instruction for the force sensing pipeline.

# ROS Package

The ROS package associates with the force sensing is fsr-glove. Running this package requires root access (by `sudo su` within the workspace).

The following command connect to the taxels network that enables the full functionality of force sensing.

```
rosrun fsr-glove fsr-glove --normal
```

Alternatively, running the following command just connects to a single taxel that is convenient for calibrating the force sensor. 

```
rosrun fsr-glove fsr-glove --calib
```