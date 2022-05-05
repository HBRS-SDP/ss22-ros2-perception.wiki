# Welcome to the ss22-ros2-perception wiki!

## ROS2 Missing features

### 1. PCL

* PCL library is not ported completely.
* Open issue: https://github.com/ros-perception/perception_pcl/issues/225
* https://github.com/mikeferguson/ros2_cookbook/blob/main/rclcpp/pcl.md

### 2. Message filters

* Message filters are not compatible with the Lifecycle Nodes (in Foxy)
* Featured added in Humble: https://github.com/ros2/message_filters/commit/a3e415f0f549655f49a671cf04d57e68e2bdbb77

### 3. Lifecycle

* Automatic transition of lifecycle entities when node transitions: https://github.com/ros2/rclcpp/pull/1863 (humble)
* https://github.com/ros2/rclcpp/pull/1836

## Resources

* Dynamic parameters: https://github.com/mikeferguson/ros2_cookbook/blob/main/rclcpp/parameters.md
* tf2 - message filters - lifecycle node support: https://github.com/ros2/geometry2/pull/108

## Helpful links from ROS answers:

* Difference between ROS2 spin_some, spin_once, and spin_until_future: https://answers.ros.org/question/296480/functional-difference-between-ros2-spin_some-spin_once-and-spin_until_future/ 

* Non-blocking keyboard inputs: 
https://answers.ros.org/question/63491/keyboard-key-pressed/

* VS Code setup for ROS:
https://answers.ros.org/question/346258/vs-code-cant-find-the-headerfiles-even-when-workspace-compiles-without-error/

## Process flow

* on_configure()
  * `image_sub_` and `cloud_sub_ `starts subscribing to the respective topics.
  * `msg_sync_` is initialized, but callback is not registered.
* on_activate()
  * `msg_sync_` callback is registered, and the data is synchronized from subscribers and sent to further processing.
* on_deactivate()
  * `image_sub_` and `cloud_sub_` are unsubscribed.
  * `msg_sync_` is reset.

## Summary of some important concepts in ROS2:

### 1. Lifecycle nodes:
* Lifecycle nodes are managed nodes state machines. It has primary and transition states.
* Task is performed in primary states (steady states).
* Transition states (intermediate states) indicate if the transition between two states is successful.
* In a service client lifecycle, an external user can control the lifecycle of the nodes
* Application - For some devices which take a long booting time such as laser or camera, we can perform activities in their configuring state.
* currently, subscriber is not provided by the Lifecycle class.
![image](https://user-images.githubusercontent.com/90771070/164327689-04dceaa2-bbad-41c3-96fa-76921d4023cf.png)
* Reference - [https://github.com/ros2/demos/blob/foxy/lifecycle/README.rst](https://github.com/ros2/demos/blob/foxy/lifecycle/README.rst)

### 2. Composition
* ROS2 component is similar to ROS1 nodelet. 
* With components, it's easy to 
    1. Add common concepts like lifecycle to an existing node. 
    2. Run multiple nodes in separate processes (easy to debug individual nodes)
    3. Run multiple nodes in a single process (for efficient communication - Intra Process Communication)
* Multiple components can be registered in the same shared library.
* Reference - [https://docs.ros.org/en/foxy/Concepts/About-Composition.html#writing-a-component](https://docs.ros.org/en/foxy/Concepts/About-Composition.html#writing-a-component)

### 3. Quality of service:
* Quality of Service (QoS) policies handles communication between the nodes.
* If not defined, system default parameters will be chosen for the QoS profile.
* Reliability, Lifespan, and Liveliness are some of the important QoS policies.
* When compared to ROS1, ROS1 only sends "reliable" data. There is no option for "best-effort" reliability.
* For critical applications, it is important to receive image data as soon as it is captured (Reliability - 'Best Effort'). Losing 5-6 frames doesn't matter for subscribers in this case. While some subscribers need reliable data. 
* We can configure QoS profiles for both publishers and subscribers. But we have to take care of compatibility constraints if we assign different profiles to them.
* Reference - [https://docs.ros.org/en/foxy/Concepts/About-Quality-of-Service-Settings.html](https://docs.ros.org/en/foxy/Concepts/About-Quality-of-Service-Settings.html)


### 4. Message filters
* Message filters have a policy defined for each filter. These filters take messages as input and depending upon this policy, they may or may not output the message at a later point in time.
* Example - time synchronizer takes messages from multiple sources and outputs if all the received messages have the same timestamp. With C++ we can synchronize up to 9 channels.
* Each filter has different input and output types. So, not all filters are inter-connectable.
* Reference - [https://github.com/ros2/message_filters/blob/master/include/message_filters/time_synchronizer.h](https://github.com/ros2/message_filters/blob/master/include/message_filters/time_synchronizer.h)




