# Welcome to the ss22-ros2-perception wiki!

## Process flow

### **multimodal_object_recognition** node

* on_configure()
  * `image_sub_` and `cloud_sub_ `starts subscribing to the respective topics.
  * `msg_sync_` is initialized, but callback is not registered.
* on_activate()
  * `msg_sync_` callback is registered, and the data is synchronized from subscribers and sent to further processing.
* on_deactivate()
  * `image_sub_` and `cloud_sub_` are unsubscribed.
  * `msg_sync_` is reset.


### **lifecycle_controller** node

* lifecycle controller is a simple independent service client used to control a lifecycle node. Please follow the below steps for running.
* For simplicity lifecycle_talker node (provided in ROS2 demos) is used for demonstration. 

Step1:
* Run the lifecycle_talker in terminal 1 using the command below (make sure to source your workspace).
```
ros2 run lifecycle lifecycle_talker 
```

Step2:

* Run the lifecycle_controller in terminal 2 using the command below.

```
ros2 run mir_object_recognition lifecycle_controller 
```
* After running the lifecycle_controller we can see the following output as shown below.

<img src="https://github.com/HBRS-SDP/ss22-ros2-perception/blob/rolling-devel/images/lc_cntrl_out.png" >

Step3:

* Using the keyboard inputs, we can control the lifecycle_controller by changing states. The current state is also displayed.

<img src="https://github.com/HBRS-SDP/ss22-ros2-perception/blob/rolling-devel/images/lc_cntrl_state_chng.png" >

* Simultaneously we can observe the activity in the lifecycle_talker in terminal 1.

<img src="https://github.com/HBRS-SDP/ss22-ros2-perception/blob/rolling-devel/images/lc_talker_out.png" >

* By default lifecycle_controller controls the lc_talker node. In order to change the lifecycle node, we need to provide additional arguments.
```
ros2 run mir_object_recognition lifecycle_controller --ros-args -p lifecycle_node_name:=multimodal_object_recognition
```

* If a lifecycle node is not available the following error is displayed. Kill the node and re-run once the lifecycle node is available.

<img src="https://github.com/HBRS-SDP/ss22-ros2-perception/blob/rolling-devel/images/lc_cntrl_out_error.png" >
