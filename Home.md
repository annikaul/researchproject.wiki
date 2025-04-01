This project is mainly used for streaming a colored point cloud. For that data from a lidar sensor, as well as images from a camera are recorded in a certain file structure. The data is then processed to a colored point cloud.
# Submodules
* **chadbench:** This module provides the functionality for recording lidar data and images from a camera in a certain file structure (https://github.com/annikaul/chadbench.git)
* **hyperspace:** This module provides the functionality for processing the data from the chadbench module into a colored point cloud and displaying it (https://gitlab.informatik.uni-osnabrueck.de/hyperspace/hyperspace.git (Branch: feature/akaul-researchproject))


# Continuation of the project
The project successfully colors in a point cloud with images of a camera. But at the moment, there are some issues, that should be looked at before further processing the colored point cloud. 

One issue is the cameracalibration done with the calibrate-camera.sh script. The image that is used in the code in the hyperspace file calibration.py does not match the image that is projected by the point cloud too well. If the images can be made more similar, the camera calibration might work better.

Another issue is that the point cloud contains colors that are not present in the camera images or real life (mostly cyan, green and yellow). For colors that are more accurate, this issue should be fixed.

The last issue that needs to be worked on, is that in the script project_colored_pc.py (in hyperspace), when adding another point cloud to the total point cloud, the rotation uses a wrong centering point.

The following image show how the point cloud might look like after calibration:

![PC_afterCalibration](https://github.com/user-attachments/assets/7a5c5298-d554-4e29-9ae0-f6416f5a845d)

And after coloring in a point cloud from live data:

![PC_afterColoration](https://github.com/user-attachments/assets/18f54673-7972-4ee4-bb1b-f7cc4126cfad)


A continuation of the project is possible e.g. by adding more cameras to cover more space of the real world in the point cloud at once. For that, the files that need to be worked on are start-sync-saver.sh, synchronized_data_node.py, calibration.py, project_colored_pc.py. A second camera can be added in the files similarly to the existing camera.

