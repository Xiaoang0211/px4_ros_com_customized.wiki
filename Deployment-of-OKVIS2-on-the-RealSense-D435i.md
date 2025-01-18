# Modular Integration of RealSense D435i with OKVIS2  

## Overview  

OKVIS2 provides native support for the RealSense D455 and D435i sensors. To improve the modularity and maintainability of our application, we implemented a custom RealSense D435i advertiser within the offboard control repository.  

The advertiser acts as a re-publisher for the IMU and camera topics published by the ros2 package `realsense_ros2`. The detailed topic list is as follows:  

### Re-Published Topics  

- **/camera/camera/accel/sample**  
  *Type*: `sensor_msgs/msg/Imu`  
  *Description*: Linear accelerations  

- **/camera/camera/gyro/sample**  
  *Type*: `sensor_msgs/msg/Imu`  
  *Description*: Angular velocities  

- **/camera/camera/color/camera_info**  
  *Type*: `sensor_msgs/msg/CameraInfo`  
  *Description*: RGB camera intrinsic parameters  

- **/camera/camera/color/image_raw**  
  *Type*: `sensor_msgs/msg/Image`  
  *Description*: Raw RGB image  

- **/camera/camera/aligned_depth_to_color/camera_info**  
  *Type*: `sensor_msgs/msg/CameraInfo`  
  *Description*: Aligned depth camera intrinsic parameters (identical to RGB intrinsics)  

- **/camera/camera/aligned_depth_to_color/image_raw**  
  *Type*: `sensor_msgs/msg/Image`  
  *Description*: Aligned depth image with RGB image  

- (optional) **/camera/camera/depth/camera_info**  
  *Type*: `sensor_msgs/msg/CameraInfo`  
  *Description*: Depth camera intrinsic parameters  

- (optional) **/camera/camera/depth/image_raw**  
  *Type*: `sensor_msgs/msg/Image`  
  *Description*: Raw depth image  

### Extrinsic Parameters for Configuration  

The extrinsic parameters of the depth camera are not re-published but are used to configure OKVIS2:  

- **/camera/camera/extrinsics/depth_to_accel**  
- **/camera/camera/extrinsics/depth_to_gyro**  
- **/camera/camera/extrinsics/depth_to_color**  

---

## IMU and Camera Frame Alignment  

Localization in our application uses the Earth-fixed North-East-Down (NED) frame as the local reference. The robot's body frame corresponds to the initial IMU pose.  

An analysis of the RealSense D435i topics reveals that the IMU frame is directionally aligned with the camera frame, with a minor translation offset:  

<img src="https://github.com/user-attachments/assets/81876e40-3715-423a-a136-3b22b116464b" alt="extrinsics" width="600"/>  

From the above figure, it is clear that the accelerometer and gyroscope exhibit no significant offset. This consistency simplifies the integration.  

Furthermore, this setup aligns with OKVIS2’s convention, where there is no rotational offset between the camera and IMU (accelerometer and gyroscope) frames:  

<img src="https://github.com/user-attachments/assets/0c496eff-b9a3-403d-96a1-2261ba7592ea" alt="okvis2_extrinsics" width="600"/>

---
