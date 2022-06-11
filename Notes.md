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