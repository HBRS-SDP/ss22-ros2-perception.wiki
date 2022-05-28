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

### 4. cv_bridge import issue

* https://github.com/HBRS-SDP/ss22-ros2-perception/issues/13