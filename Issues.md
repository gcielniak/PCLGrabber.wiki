#Hardware setup
 - Ensenso sensor requires a static IP.

#Data formats

## Point Clouds
 - PointXYZRGBA
 - PointXYZ for depth only (less important)

## Images
 - pcl::io::Image, pcl::io::DepthImage (OpenNI2 grabbers, PCL >= 1.7.2)
 - pcl::openni_wrapper::Image, pcl::openni_wrapper::DepthImage (OpenNI grabbers, PCL >= 1.0.0)
 - pcl::PCLImage, pcl::PCLDepthImage (ROS format, PCL >= 1.7.0)

