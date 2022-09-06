* Pointer typedefs
  1. for std: \
     `typedef std::shared_ptr<PointCloud> PointCloudSPtr;`\
     `typedef std::shared_ptr<const PointCloud> PointCloudConstSPtr`;

  2. for boost:\
     `typedef PointCloud::Ptr PointCloudBSPtr;`\
     `typedef PointCloud::ConstPtr PointCloudConstBSPtr;`\

* Points to re-check in multimodal_object_recognition.cpp:
     1. Publish debug function : cluster_visualizer_pc_ and cluster_visualizer_rgb_ publishers - PointT was removed from the publish statements. Commented line still shows original.
     2. Datacollection : code written in main node in recognize point cloud function, and parameter defined in constructor. move them once inheritance between nodes is figured out. 

* Intel RealSense package setup:
     1. The main ROS2 repository for Intel RealSense is [here](https://github.com/IntelRealSense/realsense-ros/tree/ros2-beta) 
     2. Install the latest Intel RealSense SDK 2.0 by using option 1 in the link above ( i.e. install from [Linux Debian Installation Guide](https://github.com/IntelRealSense/librealsense/blob/master/doc/distribution_linux.md#installing-the-packages))
     3. Follow the installation steps 3-6 from the same ROS2 repository
     4. After successful build run the below command to check 
        ```
          ros2 launch realsense2_camera rs_launch.py depth_module.profile:=1280x720x30 pointcloud.enable:=true
        ```
     5. Relevant topics to subscribe 
        ```
          /camera/color/camera_info
          /camera/color/image_raw
          /camera/depth/color/points
        ```
     5. Common issues:
         
         1. In step 4(In installation instructions) , after running the below command we might get the following error
          ```
          $ rosdep install -i --from-path src --rosdistro $ROS_DISTRO --skip-keys=librealsense2 -y
          ```
            
          ```
          ERROR: the following packages/stacks could not have their rosdep keys resolved to system dependencies:
          realsense2_camera: No definition of [diagnostic_updater] for OS version [focal]
          realsense2_description: No definition of [xacro] for OS version [focal]
          ```
          Working solution:
          manually install the packages via apt as shown below
          
          ```
          sudo apt install ros-rolling-diagnostic-updater
          sudo apt install ros-rolling-xacro
          sudo apt install ros-rolling-cv-bridge      
          ```
* Composition in ROS2:

    In ROS2, the recommended way of coding is using something akin to a nodelet, called a Component. These components are built into a shared library, and are then loaded by a container process at runtime. One main advantage of composition is that the deployment of the components will be a run-time decision and will give the operator more freedom in choosing between running the different nodes/components in different processes for debugging and fault isolation, and running in the same process for reduced overhead and efficient intraprocess communication.

    In this package, we follow this recommendation and have defined the multimodal object recognition node as well as the data collector node as components and calling it via the executor defined in the corresponding launch files.

* Data collector node:

    The data collector node, or rather, a component, is written as a separate executable, in order to provide the user the functionality of recording the pointcloud and the RGB image information from the multimodal object recognition node, but without executing all the other functionalities included in it, like the RGB and pointcloud based object recognition. The current application of this component is limited to being a minimal version of the mmor node that can be executed to store the pointcloud and RGB image, but additional applications are being considered.


