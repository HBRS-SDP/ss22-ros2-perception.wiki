* Pointer typedefs
  1. for std: \
     `typedef std::shared_ptr<PointCloud> PointCloudSPtr;`\
     `typedef std::shared_ptr<const PointCloud> PointCloudConstSPtr`;

  2. for boost:\
     `typedef PointCloud::Ptr PointCloudBSPtr;`\
     `typedef const PointCloud::Ptr PointCloudConstBSPtr;`\