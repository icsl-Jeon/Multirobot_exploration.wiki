the gmapping doesn't fit our concern:

# recognition phase

## methods 

### 1. depth images-> laserscans(2D) of multiple robots -> merge them to one PointCloud2   

### 2. depth images-> PointCloud of multiple robots -> merge them into one PointCloud -> convert PCL to PCL2  

* depth images-> Pointcloud
http://wiki.ros.org/depth_image_proc
* PointCloud -> PointCloud2
http://wiki.ros.org/point_cloud_converter