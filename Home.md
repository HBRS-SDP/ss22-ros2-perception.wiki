# Welcome to the ss22-ros2-perception wiki!

## Process flow

> Note: Make sure to source the ROS rolling and devel in all the terminals

### **Camera feed**

**Step 1:**

* If running in the simulation, run the bag file in loop in terminal 1 using the command below:
```
ros2 bag play -l bag_files/test_bagfile_#
```

### **multimodal_object_recognition** node

**Step 2:**

* Run the multimodal_object_recognition launch file in terminal 2 using the command below (make sure to source your workspace).
```
ros2 launch mir_object_recognition multimodal_object_recognition.launch.py 
```
* Once the node is launch is up and running, move to step 3

Structure:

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

**Step 3:**

* Run the lifecycle_controller in terminal 3 using the command below.

```
ros2 run lifecycle_controller lifecycle_controller 
```
* lifecycle_controller is by default set to work with multimodal_object_recognition (mmor) node.
* If you want to configure it for a different node:
```
ros2 run lifecycle_controller lifecycle_controller --ros-args -p lc_name:=node_name
```
* After running the lifecycle_controller we can see the following output as shown below.

<img src="https://github.com/HBRS-SDP/ss22-ros2-perception/blob/rolling-devel/images/lc_cntrl_out.png" >


**Step 4:**

* Using the keyboard inputs, we can control the lifecycle_controller by changing states. The current state is also displayed.

<img src="https://github.com/HBRS-SDP/ss22-ros2-perception/blob/rolling-devel/images/lc_cntrl_state_chng.png" >

* Simultaneously we can observe the activity in the multimodal_object_recognition in terminal 2.

<img src="https://github.com/HBRS-SDP/ss22-ros2-perception/blob/rolling-devel/images/lc_talker_out.png" >


* If a lifecycle node is not available the following error is displayed. Kill the node and re-run once the lifecycle node is available.

<img src="https://github.com/HBRS-SDP/ss22-ros2-perception/blob/rolling-devel/images/lc_cntrl_out_error.png" >

### **Dynamic parameter reconfigure**

**Step 5:**

* Run the rqt_reconfigure to dynamically change parameters via gui in terminal 4 using the command below:
```
ros2 run rqt_reconfigure rqt_reconfigure
```
* Click 'Enter' after changing any input field values.

### **Visualization**

Step 6:

* Run the rviz2 to view the pointclouds and other relevant data in terminal 5 using the command below:
```
rviz2
```

## **CLI commands for composition**

* To list active components and component container:
```
ros2 component list
```

* To load a component to an active component container:
```
ros2 component load /<component_container> <package_name> <namespace>::<component_name> 
```
eg:
```
ros2 component load /MMOR_container mir_object_recognition perception_namespace::DataCollector 
```
* To unload a component:
```
ros2 component unload /<component_container> <id_from_component_list>
```
eg:

<img src="https://github.com/HBRS-SDP/ss22-ros2-perception/blob/rolling-devel/images/unloading_component_example.png" >