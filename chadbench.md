# General
The chadbench submodule is responsible for saving the data that is needed to colorize and show a point cloud.

# Data structure
The data of the lidar sensor and the camera images are saved to a defined file structure in the folder chadbench/sampledata/raw. The file structure is the following:

raw
>'- 00000000
>>'- cam_00000000
>>>'- 00000000
>>>>'- // 1st Camera image + meta data<br>

>>>'- 00000001
>>>>'- // 2nd Camera image + meta data<br>
    ...

>>'- lidar_00000000
>>>'- 00000000
>>>>'- // 1st Lidar data data + meta data<br>

>>'- 00000001
>>>'- // 2nd lidar data + meta data

Each directory also contains meta data about the directory.

# Saving data
Every functionality of the project can be run via a script in the scripts folder. The scripts that are important for streaming a colored point cloud are combined-record.sh and calibrate-camera.sh. It is recommended to run the calibration script first if it has not been run in a while. This creates are more accurately colored point cloud.

The script calibrate-camera.sh starts the ros2 daemon and runs the ouster-record.sh script. That script launches an ouster ros node, with which live lidar data is streamed and recorded. In parallel, the script start-sync-saver.sh is started. That script starts a usb_cam node, to receive data from a camera. It also starts a synchronized_data node, which is developed in the package synchronized_data. The node is responsible for simultaneously saving lidar data and camera images in the file structure explained above. For this, topics with timestamps containing the same time measurements are needed. To achieve this, for multiple topics, the node subscribes to the topic and republishes it with a new timestamp that is used by the ApproximateTimeSynchronizer. 

For each device, data is saved to a new directory that has the same name, if the timestamp is the same, e.g. cam_00000000/00000001 and lidar_00000000/00000001. Additionally meta data for each directory and file is saved in yaml files.
