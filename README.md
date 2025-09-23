# tdt4265-mini-project

## Object Detection with LiDAR Data from Trondheim

Navigate the complexities of real-time perception for autonomous vehicles. In this option, you will work
on a LiDAR and / or a natural image dataset collected by the NAPLab at NTNU.
There has been major advancements in Autonomous driving in recent years, attributed to computer
vision (DL). However, such models are mostly focused on driving in ideal conditions, and thus struggles
with challenging conditions like snowy roads. One way to localize the road in winter time is by relying
on the location of snow poles, which are typically erected on either side of the road in areas prone to
snow in the winter. Your task here is to perform real time object detection of snow poles, in order to
further develop AD capabilities in winter conditions.


### Dataset:
There are two separate datasets for this task. The first dataset is a selection of natural images
(RGB), and the second dataset consists of LiDAR images.

The labels for both datasets consists of 1 bounding box class (snow poles) in the YOLO format.

### Model 
Ultralytics YOLO models YOLOn8, YOLO8s, YOLO11n and YOLO11s are used to predict poles. 
The YOLO8- and YOLO11 modeles are made by Glenn Jocher and Jing Qiu, https://github.com/ultralytics/ultralytics

