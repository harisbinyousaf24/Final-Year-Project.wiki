## **MY FINAL YEAR PROJECT**: 
### **MOTION CONTROL OF UNMANNED GROUND VEHICLE USING COMPUTER VISION AND 3D MAPPING**

### **Introduction**:
Many Self Driving Cars we see nowadays are equipped with sensors that work in fusion with each other to tell the car exactly what to do! This Final Year Project was inspired by the very same idea of how actually self driving or self maneuvering cars nowadays work and how much we can apply autonomy in our Robots. First the scope was defined in which me and my team members had to decide whether to prepare our robot from Static Environment perspective or Dynamic Environment perspective. Also how much would be the size of obstacles our robot can tackle with some other constraints. 
Since the idea was to cover the ground using sensors (visual or analog) to tell the robot about its position and also to avoid obstacles in its trajectory given the visual data of environment.

### **Goals**:
1. Remodeling and Modification of Hardware (Prototype)
2. Obstacle Avoidance in Static Environment
3. Obstacle Detection using Computer Vision and Image Processing
4. Environment Mapping
5. Motion Control of Robot 

### **Prototype Outlook**:
The Prototype we designed for indoor experiments was:
<p align="center">
  <img src="https://user-images.githubusercontent.com/121099575/208724335-5cf640ad-a2af-4832-9e0c-ea988e42a388.png" />
</p>

The Actual Hardware we designed for outdoor experiment was:
<p align="center">
  <img src="https://user-images.githubusercontent.com/121099575/208724765-aebf4745-f1a3-4215-bf3d-9cb2c5ff2d07.png" />
</p>

### **Project Roadway**:
This Project was divided among three major portions:
1. Designing of Hardware/ Prototype
2. Software Development (Coding etc.)
3. Testing and Performance Optimized System

In terms of Coding the sub breakdown structure was:
1. Collect data from Distance Sensors (Ultrasonic Sensors)
2. Perform Odometry using Motor Encoders along-with Ultrasonic Sensors
3. Apply Computer Vision along with Convolutional Neural Network approach to detect objects in its frame
4. Launch ROS Node for KINECT 3D Sensor to give 3D Real Time Appearance Based Mapping of Environment (RTAB-Mapping)

### Project Framework:
<p align="center">
  <img src="https://user-images.githubusercontent.com/121099575/208722930-90737a5b-61b4-4111-bfe3-df166e2cd058.png" />
</p>

### **Working of Project**:
So the working of the project was broken down into step wise:
#### Step 1: 
At this step the ultrasonic sensors were used to give distance readings from all sides. The sensors were integrated using Arduino as microcontroller and then the readings were send to Raspberry Pi environment. 
#### Step 2: 
After that the camera was set up with raspberry pi to get the visual information of the environment. This was set up because in order to detect objects that are big enough and have structural formation like chair (that aren't solid like wall structure) camera module must be useful.
#### Step 3:
The readings coming from sensor and visual data coming from camera were both fused to give a proper obstacle avoidance technique.
#### Step 4:
After that objects that were seen in the frame were needed to be detected and for that we used COCO (pre-trained Depp Learning model) using computer vision to detect objects in pathway of Robot.
#### Step 5:
At this step we had achieved Object Detection and avoidance for our Unmanned Ground Vehicle.
#### Step 6:
One important step was to do robot localization. For that either we had to use IMU sensors to determine the orientation and position of our mobile robot or we could have achieved that by using SLAM (Simultaneous Localization and Mapping).
#### Step 7:
Acquiring 2D data from the environment may have worked but already alot more work has been done using LIDAR. So we used 3D Mapping technique using Kinect 3D Sensor and applied RTAB-Mapping(Real Time Appearance Based Mapping) to acquire 3D Results from our mobile robot. 
#### Step 8:
The Kinect was set up using ROS (Robot Operating System) and results were phenomenal. Our mobile robot was generating 3D Point Cloud Data effectively!
#### Step 9:
One last final touch was to successfully integrate our mobile robot with ROS Environment, but sadly we couldn't do it because of Raspberry Pi couldn't handle such heavy process. But anyways we achieved far more than we could have imagined!

### **Results**:
Following were the results obtained:
#### Distance Data coming from sensors:
<p align="center">
  <img src="https://user-images.githubusercontent.com/121099575/208749392-4f887bbc-0de0-4bfe-8da1-9bfa59de7a7e.jpeg" />
</p>

#### Object Detection and Recognition using Dense Neural Network:
<p align="center">
  <img src="https://user-images.githubusercontent.com/121099575/208749813-0b460e06-ad7c-4e10-b8f5-e9f9d3ce6b51.jpeg" />
</p>

#### RTAB Mapping:
https://user-images.githubusercontent.com/121099575/208754670-a4f442b6-646d-4ab5-9f7b-1782566da829.mp4

